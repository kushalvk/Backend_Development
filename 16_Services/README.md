# Services_16: Service-to-Service Communication (REST vs gRPC)

One auction domain, split into two services that call each other **synchronously**. The same internal call works over **REST/JSON** or **gRPC/Protobuf** behind a single client interface, wrapped in the resilience patterns every network call needs: **timeouts, retries and a circuit breaker**.

## Contents
- [What this project demonstrates](#what-this-project-demonstrates)
- [How it works](#how-it-works)
- [Getting started](#getting-started)
- [API reference](#api-reference)
- [Guided experiments](#guided-experiments)
- [Benchmark](#benchmark)
- [Design decisions and trade-offs](#design-decisions-and-trade-offs)
- [Known limitations](#known-limitations)
- [Interview talking points](#interview-talking-points)

## What this project demonstrates
- Splitting a monolith into a **gateway** (public API, no database) and **auction-service** (owns the data)
- The same operations exposed over **REST and gRPC**, sharing one service layer
- **Transport adapter pattern**: switch REST/gRPC with one argument, public API unchanged
- **Resilience**: per-call timeouts/deadlines, retries with jittered exponential backoff, circuit breaker, graceful degradation
- **Error translation** between domain codes, HTTP statuses and gRPC statuses
- **Correlation ids** traced across both services
- **gRPC server streaming** (live bid feed), which REST can't do natively
- **Fault injection** (latency and failure rate) to watch the resilience layer react

## How it works

### 1. Why two services
The **gateway** is the public face: it validates the request shape, assigns a request id, and returns clean JSON. It has **no database**.
The **auction-service** owns all auction data in its own MongoDB database.

When a client asks for an auction, the gateway doesn't have the data, so it makes a **synchronous call** to auction-service and waits for the answer. Use a synchronous call when the caller needs the result to continue (validate and place a bid). Use events (see `Events_13`) when the caller doesn't need to wait.

```mermaid
flowchart LR
    C[Client] -->|HTTP + JSON| G[Gateway :3000]
    G -->|REST + JSON :4001| A[auction-service]
    G -->|gRPC + Protobuf :50051| A
    A --> M[(MongoDB)]
```
The gateway uses **one** of the two internal transports per run, chosen at startup.

### 2. Life of a request
```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant R as Resilience layer
    participant A as auction-service
    participant DB as MongoDB

    C->>G: GET /api/auctions/:id
    G->>G: assign x-request-id
    R->>R: breaker allows the call? start 1500ms timer
    G->>R: getAuction(id)
    R->>A: REST GET /internal/auctions/:id (or gRPC GetAuction)
    A->>DB: findById
    DB-->>A: document
    A-->>R: Auction DTO
    R-->>G: result
    G-->>C: 200 JSON
```
If the call times out or the service is unreachable, the resilience layer may retry (reads only) and records the failure in the circuit breaker.

### 3. REST vs gRPC: what actually happens on the wire

**REST**: resources and verbs over HTTP, with human-readable JSON.
```
GET /internal/auctions/6710a1b2c3d4e5f678901234 HTTP/1.1
x-request-id: demo-123

HTTP/1.1 200 OK
{"success":true,"auction":{"id":"6710...","playerName":"Virat Sharma","currentBid":300, ...}}
```

**gRPC**: contract-first procedure calls over HTTP/2 with binary Protobuf.
```
POST /auction.v1.AuctionService/GetAuction        (HTTP/2)
content-type: application/grpc
x-request-id: demo-123                            (gRPC "metadata" = headers)
<binary Protobuf message: field 1 = "6710...">

response:  <binary Protobuf Auction message>
trailers:  grpc-status: 0                         (0 = OK)
```

The gRPC contract lives in `proto/auction.proto`:
```proto
rpc GetAuction (GetAuctionRequest) returns (Auction);

message Auction {
  string id = 1;
  string player_name = 2;
  double current_bid = 4;
  ...
}
```
The numbers (`= 1`, `= 2`) are the **field numbers**. They are what travels on the wire, not the field names. That's why you must never renumber or reuse them and may only add new fields. It's the whole backward-compatibility rule of Protobuf.

| | REST / JSON | gRPC / Protobuf |
|---|---|---|
| Contract | OpenAPI (optional, separate from code) | `.proto` is mandatory, with typed client codegen |
| Wire format | Text (JSON) | Binary, typically smaller and cheaper to parse |
| Transport | HTTP/1.1 or HTTP/2 | HTTP/2 only (multiplexed, long-lived connections) |
| Streaming | SSE/WebSocket bolt-ons | Native: server, client and bidirectional |
| Errors | HTTP status plus a custom body | Fixed status-code set plus a message |
| Deadlines | Manual, per hop | First-class, and propagate across hops |
| Browser | Native | Needs a gRPC-web proxy |
| Debugging | curl, browser, anything | grpcurl or Postman, with binary on the wire |
| Caching | HTTP caching and CDNs | None built in |
| Best for | Public APIs, third parties | Internal service-to-service, streaming, polyglot teams |

### 4. One interface, two transports
The gateway's routes never mention REST or gRPC. They call `auctionClient.getAuction(...)`. Two adapters implement the same methods and return the same shapes, and `gateway/clients/index.js` picks one at startup (`node gateway/index.js grpc`).

```mermaid
flowchart TD
    R[routes.js] --> RC[resilientCall: timeout, retry, breaker]
    RC --> AC{auctionClient}
    AC -->|rest| RE[auction.rest.client.js]
    AC -->|grpc| GR[auction.grpc.client.js]
```
Swapping transports changes nothing for API consumers. This is the same ports-and-adapters idea as the repository layer, applied to a network boundary.

### 5. Resilience: surviving a slow or broken dependency

**Timeouts and deadlines.** Every call has a 1500 ms budget (`CALL_TIMEOUT_MS`). REST uses `AbortSignal.timeout`. gRPC sets a *deadline* (an absolute point in time). Without a timeout, one hung service hangs every caller (a cascading failure).

**Retries.** Only where it's safe:

| Operation | Retries | Why |
|---|---|---|
| `GET /auctions/:id` | 2 | Reads are idempotent |
| `GET /rooms/:id/dashboard` | 1 per sub-call | Reads are idempotent |
| `POST /bids` | **0** | A timeout leaves the outcome unknown. Replaying a write could apply it twice |

Retryable errors are `UNAVAILABLE` and `DEADLINE_EXCEEDED`. The wait before attempt *n* is `100ms x 2^(n-1) x random(0.5 to 1.5)`: exponential backoff plus **jitter**, so many callers don't retry in lockstep.

**Circuit breaker.** After 5 consecutive infrastructure failures the breaker opens, and calls fail instantly with `CIRCUIT_OPEN` without touching the network. After 10 s one trial request is allowed through.

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> OPEN: 5 consecutive failures
    OPEN --> HALF_OPEN: after 10s
    HALF_OPEN --> CLOSED: trial succeeds
    HALF_OPEN --> OPEN: trial fails
```
Only `UNAVAILABLE`, `DEADLINE_EXCEEDED` and `INTERNAL` count as failures. Business answers like `NOT_FOUND` mean the service is healthy and never trip it.

**Graceful degradation.** The dashboard endpoint calls two things **in parallel** (`Promise.allSettled`): the auction list (core) and the room stats (nice to have). If only the stats fail, it still answers with `degraded: true`.

### 6. Error translation
The service speaks **domain codes**. Each transport translates them, and clients only ever see the gateway's contract.

| Situation | Domain code | auction-service REST | gRPC status | Gateway HTTP |
|---|---|---|---|---|
| Bad id or amount | `INVALID_ARGUMENT` | 400 | `INVALID_ARGUMENT` (3) | 400 |
| Not found | `NOT_FOUND` | 404 | `NOT_FOUND` (5) | 404 |
| Bid too low, auction inactive, already highest bidder | `FAILED_PRECONDITION` | 409 | `FAILED_PRECONDITION` (9) | 409 |
| Service down or injected failure | `UNAVAILABLE` | 503 | `UNAVAILABLE` (14) | 503 |
| Call exceeded its budget | `DEADLINE_EXCEEDED` | n/a (client-side) | `DEADLINE_EXCEEDED` (4) | 504 |
| Breaker open | `CIRCUIT_OPEN` | n/a | n/a | 503 |
| Unexpected downstream error | `INTERNAL` | 500 | `INTERNAL` (13) | 502 |

### 7. Correlation ids
The gateway generates an `x-request-id` (or accepts the caller's) and forwards it as an HTTP header on REST calls and as **metadata** on gRPC calls. Both services log it, so one request can be traced across logs.

### 8. Streaming (gRPC only)
`WatchAuction` is a **server-streaming** RPC: one request, then a long-lived stream of `BidUpdate` messages, one per accepted bid. REST would need SSE or WebSockets to do the same.

## Tech stack
Node.js, Express 5, Mongoose, `@grpc/grpc-js`, `@grpc/proto-loader`, Protocol Buffers, MongoDB. HTTP calls use Node's built-in `fetch`.

## Project structure
```
Services_16/
├── proto/
│   ├── auction.proto          # the gRPC contract
│   └── load.js                # loads the proto for both services
├── auction-service/           # owns the data; REST :4001 + gRPC :50051
│   ├── models/ repository/    # MongoDB access
│   ├── service/               # business rules (transport-agnostic)
│   ├── transport/rest.js      # REST adapter
│   ├── transport/grpc.js      # gRPC adapter (incl. streaming)
│   ├── chaos.js               # runtime fault injection
│   └── index.js
├── gateway/                   # public API :3000, no database
│   ├── clients/               # rest + grpc adapters, same interface
│   ├── resilience/            # circuit breaker + retry wrapper
│   ├── middleware/            # request id, error handler
│   └── routes.js
├── scripts/                   # seed, watch (streaming), benchmark
└── .env
```
In production each service would have its own `package.json` and Dockerfile. They share one here for simplicity.

## Getting started

**Prerequisites:** Node.js 20+ and MongoDB running on `localhost:27017`.

```bash
npm install express mongoose dotenv @grpc/grpc-js @grpc/proto-loader
npm install --save-dev nodemon
```

Create `.env`:
```
AUCTION_MONGO_URI=mongodb://localhost:27017/auction_svc
AUCTION_REST_PORT=4001
AUCTION_GRPC_PORT=50051
AUCTION_REST_URL=http://127.0.0.1:4001
AUCTION_GRPC_ADDR=127.0.0.1:50051
GATEWAY_PORT=3000
TRANSPORT=rest
CALL_TIMEOUT_MS=1500
CB_THRESHOLD=5
CB_RESET_MS=10000
```
(`127.0.0.1` instead of `localhost` avoids IPv6 `::1` resolution problems on Windows.)

```bash
npm run seed                    # test data
npm run start:auction           # terminal 1
npm run start:gateway:rest      # terminal 2   (or: npm run start:gateway:grpc)
```
The gateway is now at `http://localhost:3000/api`.

**Seed data:** room `665f1a2b3c4d5e6f78901111`. Auctions: `6710a1b2c3d4e5f678901234` (live, bid 300), `...235` (live, bid 450), `...236` (upcoming), `...237` (sold, 800). Users: `6710a1b2c3d4e5f678905678` and `6710a1b2c3d4e5f678905679`.

## API reference

### Gateway (public), base `http://localhost:3000/api`
| Method | Path | Notes |
|---|---|---|
| GET | `/auctions/:id` | Single read, 2 retries |
| POST | `/bids` | Body `{ "auctionId", "userId", "amount" }`, no retries |
| GET | `/rooms/:roomId/dashboard` | Parallel fan-out, returns `{ auctions, stats, degraded }` |
| GET | `/health/downstream` | Active transport and circuit-breaker state |

Errors: `{ "success": false, "code": "NOT_FOUND", "message": "...", "requestId": "..." }`.

### auction-service internal REST, base `http://127.0.0.1:4001`
| Method | Path |
|---|---|
| GET | `/internal/auctions/:id` |
| GET | `/internal/rooms/:roomId/auctions` |
| GET | `/internal/rooms/:roomId/stats` |
| POST | `/internal/auctions/:id/bids` (body `{ userId, amount }`) |
| GET / POST | `/internal/chaos` (dev only, see experiments) |
| GET | `/health` |

### gRPC `auction.v1.AuctionService`, `127.0.0.1:50051`
| RPC | Request | Response | Kind |
|---|---|---|---|
| `GetAuction` | `GetAuctionRequest` | `Auction` | unary |
| `ListAuctionsByRoom` | `ListAuctionsRequest` | `ListAuctionsResponse` | unary |
| `GetRoomStats` | `GetRoomStatsRequest` | `RoomStats` | unary |
| `PlaceBid` | `PlaceBidRequest` | `PlaceBidResponse` | unary |
| `WatchAuction` | `WatchAuctionRequest` | stream of `BidUpdate` | server streaming |

Postman can call it directly: New, then gRPC, import `proto/auction.proto`, and target `127.0.0.1:50051`.

## Guided experiments
Chaos controls: `POST http://127.0.0.1:4001/internal/chaos` with `{ "latencyMs": 0, "failRate": 0 }` resets everything.

| # | Do this | Expected result |
|---|---|---|
| 1 | `GET /auctions/6710a1b2c3d4e5f678901234` with header `x-request-id: demo-123` | Same id in the response header and in **both** services' logs |
| 2 | `GET /auctions/000000000000000000000000`, then `GET /auctions/123` | `404 NOT_FOUND`, then `400 INVALID_ARGUMENT` |
| 3 | `POST /bids` as user `...5679`, amount `350` on `...234` | `200`, `previousBidderId` is `...5678`. Repeating gives `409 already hold the highest bid` |
| 4 | `GET /rooms/665f1a2b3c4d5e6f78901111/dashboard` | Auctions sorted by bid, `degraded: false`. Latency is the slower call, not the sum |
| 5 | Restart the gateway with `npm run start:gateway:grpc` and repeat 1 to 4 | **Identical** responses. Only logs differ (`via GRPC`, `[auction-grpc]` lines) |
| 6 | Chaos `{ "latencyMs": 3000 }`, then `GET /auctions/...234` | 2 retry warnings, then `504 DEADLINE_EXCEEDED` after about 5 s. Retries multiplied the wait and the load |
| 7 | Chaos `{ "failRate": 0.5 }`, then call `GET /auctions/...234` and `POST /bids` about 10 times each | Reads almost always succeed (retries). Bids fail about half the time (no retries) |
| 8 | Chaos `{ "failRate": 1 }`, call `GET /auctions/...234` twice | Breaker opens, responses become instant `503 CIRCUIT_OPEN`, and auction-service logs go silent. Check `/health/downstream` |
| 9 | Reset chaos, wait 10 s, call again | Log shows `HALF_OPEN` then `CLOSED` |
| 10 | Stop auction-service | Fast `503 UNAVAILABLE` on both transports, then the breaker opens |
| 11 | `npm run watch`, then place bids | Each bid appears in the watcher in real time (gRPC streaming) |

## Benchmark
```bash
npm run bench -- getAuction 3000 50
node scripts/seed.js 500                 # adds 500 auctions so list payloads are large
npm run bench -- listAuctionsByRoom 1000 20
npm run seed                             # restore the small dataset
```
Record your results:

| Call | Transport | Req/sec | avg ms | p95 ms | p99 ms |
|---|---|---|---|---|---|
| `getAuction` | REST | | | | |
| `getAuction` | gRPC | | | | |
| `listAuctionsByRoom` (500 docs) | REST | | | | |
| `listAuctionsByRoom` (500 docs) | gRPC | | | | |

How to read it: for a single small document the MongoDB round trip dominates, so the transports look similar. The gap should widen with larger payloads, where serialization and size matter. Numbers are relative to your machine.

## Design decisions and trade-offs
- **Database per service.** Only auction-service touches MongoDB. The gateway reaches data through the API alone, so each side can deploy and scale independently.
- **Domain errors at the core, translation at the edge.** Services never throw HTTP or gRPC codes, which is what makes the transports interchangeable.
- **Only infrastructure failures trip the breaker.** Counting `NOT_FOUND` would open the circuit on a healthy service.
- **Writes aren't auto-retried.** After a timeout the bid may or may not have committed. A safe write retry needs an **idempotency key**.
- **Every attempt passes through the breaker**, so retries can trip it, and `CIRCUIT_OPEN` is never retried.
- **Atomic bid update in the database**, not check-then-write in application code.
- **REST between services is still valid.** gRPC wins on streaming, strict contracts and per-call overhead, but for a few internal endpoints REST's tooling and simplicity is a legitimate choice.

## Known limitations
- Insecure gRPC channel and no service-to-service authentication. Production needs TLS (ideally mutual TLS).
- The chaos endpoint is unauthenticated and must never ship.
- `WatchAuction` uses an in-process `EventEmitter`, so it only reaches streams on the **same** instance. Several replicas would need a shared bus (Redis Streams, as in `Events_15`).
- The `.proto` is loaded from a shared folder. In a real setup it would be a versioned package.
- gRPC behind a plain L4 load balancer pins all calls to one pod (HTTP/2 multiplexing). It needs an L7 balancer or client-side balancing. See `Scaling_17`.

## Interview talking points
- **When gRPC over REST?** Internal service-to-service calls, streaming, strict typed contracts, polyglot teams. REST for public APIs and browser clients.
- **Why does the `.proto` use numbered fields?** The number is the wire identity. Renaming is safe, renumbering is not, and old and new services stay compatible as long as you only add fields.
- **Why jitter in backoff?** Without it, many callers retry at the same instants and re-overload a recovering service.
- **What does a circuit breaker buy you?** It protects the caller's resources and gives the callee room to recover by failing fast instead of queueing doomed calls.
- **Why not retry the bid POST?** The outcome of a timed-out write is unknown. Retries need idempotency keys.
- **What are deadlines?** An absolute time budget enforced by the framework that can propagate across hops, whereas REST timeouts are per hop and manual.

## Related projects
`Events_15` (asynchronous communication via Redis Streams) and `Scaling_17` (running many instances of a service behind a load balancer).