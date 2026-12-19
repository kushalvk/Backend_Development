# Scaling_17: Horizontal Scaling

Run **N identical copies** of one API behind an nginx load balancer, and learn why "just add more instances" only works when the service is **stateless**. Every demo shows what breaks when state lives inside one process, then fixes it with shared state.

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
- Scaling an API out with `docker compose --scale` behind **nginx** (round robin, passive failover)
- The **stateless rule**: counters, sessions, race conditions, WebSocket rooms and cron jobs, each broken on purpose and then fixed
- **Redis** as shared state (sessions, counters, locks, Socket.IO adapter)
- **Atomic database updates** instead of in-process locks
- **Distributed locks** (run-once cron and mutual exclusion)
- **Liveness vs readiness** probes and **graceful shutdown**
- **Load testing** to measure what scaling out actually buys you

## How it works

### 1. Vertical vs horizontal scaling
| | Vertical (scale up) | Horizontal (scale out) |
|---|---|---|
| What you do | Give one machine more CPU/RAM | Run more copies of the app |
| Limit | The biggest machine you can buy | Shared bottlenecks (database, Redis) |
| Redundancy | None, it's a single point of failure | A dead instance is survivable |
| Cost to adopt | Nothing changes in code | The app must be **stateless** |

A single Node.js process runs your JavaScript on **one core**. `cluster`/PM2 scales across cores on one machine and containers scale across machines. They stack.

### 2. Request flow
```mermaid
flowchart LR
    C[Clients] --> N[nginx :8080]
    N --> A1[api replica 1]
    N --> A2[api replica 2]
    N --> A3[api replica 3]
    A1 & A2 & A3 --> R[(Redis)]
    A1 & A2 & A3 --> M[(MongoDB)]
```
1. A request hits nginx on port 8080.
2. nginx picks a replica (round robin) and proxies the request to it.
3. The replica handles it using **shared** stores only (MongoDB and Redis).
4. The response carries an `X-Served-By` header naming the replica that answered.

Consecutive requests from one user can land on different replicas, so **no replica may remember anything that another replica would need**.

### 3. The one rule: keep instances stateless
Anything kept in one process's memory is invisible to the other replicas. Each row below was broken on purpose and then fixed:

| State | What breaks with N instances | Fix used here | Demo endpoint |
|---|---|---|---|
| Counter in a variable | Each instance counts separately | Redis `INCR` | `/api/counter/memory` vs `/api/counter/redis` |
| Session in a `Map` | Login on A, 401 on B | Session stored in Redis with a TTL | `/api/session/memory/*` vs `/api/session/*` |
| In-process lock or "current bid" variable | Racing bids across instances corrupt state | One **atomic conditional update** in MongoDB | `POST /api/bids`, `npm run race` |
| Socket.IO rooms | Broadcast reaches only clients on the same instance | Socket.IO **Redis adapter** | `npm run ws` |
| `setInterval` cron | Job runs N times | `SET key NX PX` lock | cleanup job (logs) |
| Long exclusive job | Two instances run it at once | Mutex with token and atomic release | `POST /api/report` |

Where state *should* live: **MongoDB** for truth, **Redis** for shared ephemeral state, and the **client** for self-contained tokens (JWT), at the cost of harder revocation.

### 4. How each fix works

**Atomic bids.** The check and the write happen as one database operation:
```js
Auction.findOneAndUpdate(
  { _id, status: 'live', endsAt: { $gt: now }, currentBid: { $lt: amount } },
  { currentBid: amount, currentBidder: userId }
)
```
If two instances race, MongoDB serializes the two updates on that document and exactly one wins for each amount. The loser gets `409`.

**Real-time across instances.** Without the adapter, `io.to(room).emit()` only reaches sockets on the process that called it.
```mermaid
sequenceDiagram
    participant B as Browser on instance 1
    participant I1 as api 1
    participant R as Redis pub/sub
    participant I2 as api 2
    participant P as Bidder

    B->>I1: WebSocket connect, join auction room
    P->>I2: POST /api/bids
    I2->>I2: atomic update in MongoDB
    I2->>R: publish event (Socket.IO adapter)
    R-->>I1: deliver event
    I1-->>B: emit "bid"
```
The client uses `transports: ['websocket']`. HTTP long-polling would need every request of a session to hit the same instance (sticky sessions). A pure WebSocket is one long-lived connection and doesn't.

**Two kinds of Redis lock.**
- *Run once per time slot* (cron): `SET lock:cleanup-job <instance> PX 9000 NX`. Redis makes this atomic, so exactly one instance gets `OK`. The key is deliberately **not** deleted, because its TTL blocks the others until the next slot.
- *Mutual exclusion* (long job): `SET lock:report <random-token> PX 15000 NX`, and on release a small **Lua script** deletes the key only if the token still matches. Check-then-delete must be atomic, or you could delete a lock that expired and was acquired by someone else.

**Health and graceful shutdown.**
- `GET /health/live`: is the process up? (restart if not)
- `GET /health/ready`: should it receive traffic? It returns `503` while draining or when MongoDB/Redis are not ready.

```mermaid
flowchart LR
    A[SIGTERM] --> B[readiness returns 503]
    B --> C[wait DRAIN_MS]
    C --> D[stop accepting, finish in-flight requests]
    D --> E[close MongoDB + Redis]
    E --> F[exit 0]
```
A hard-stop timer (10 s) kills the process if draining hangs. Compose gives containers 15 s (`stop_grace_period`).

### 5. Load balancer behavior
- **Round robin** by default (`least_conn` is one commented line away).
- **Passive failover:** a failed attempt marks that instance down for 10 s (`max_fails=2`, `fail_timeout=10s`), and `proxy_next_upstream` retries the request on another instance. nginx doesn't replay non-idempotent requests (POST) that were already sent.
- **DNS caveat:** `api` resolves to every replica, but nginx resolves it **once at startup**. After any scale change, run `docker compose exec nginx nginx -s reload`.
- nginx open source has **passive** health checks only. Readiness-based routing is what orchestrators like Kubernetes add.

### 6. Connection math
Every replica owns its own MongoDB pool (`MONGO_MAX_POOL`, default 10). **Total DB connections = replicas x pool size.** Scale out without lowering the pool and you hit the database's connection limit before you hit CPU limits. The bottleneck moves downstream: app tier, then database (replicas, sharding), then Redis.

## Tech stack
Node.js, Express 5, Mongoose, ioredis, Socket.IO + `@socket.io/redis-adapter`, nginx, Docker Compose, MongoDB 7, Redis 7.

## Project structure
```
Scaling_15/
├── src/
│   ├── config/            # db (pool size), redis
│   ├── middleware/        # X-Served-By header, error handler
│   ├── models/            # auction model
│   ├── services/          # bid.service.js (atomic bid + broadcast)
│   ├── routes/            # demo.routes.js, auction.routes.js
│   ├── realtime/          # Socket.IO + Redis adapter
│   ├── jobs/              # cron job guarded by a lock
│   ├── utils/             # lock.js (runOnce + withLock), AppError
│   ├── instance.js        # hostname = container id
│   └── index.js           # health probes, graceful shutdown
├── scripts/               # seed, ws-client, race-test
├── nginx/nginx.conf
├── Dockerfile
├── docker-compose.yml
└── .env.example
```

## Getting started

**Prerequisites:** Docker Desktop (Compose v2) and Node.js 20+ (only for the helper scripts on your host).

```bash
npm install                                    # for ws-client / race-test on the host
docker compose up -d --build --scale api=3
docker compose ps
docker compose run --rm api node scripts/seed.js
```
Everything is served through nginx at `http://localhost:8080`.

**Scale out or in** (always reload nginx afterwards):
```bash
docker compose up -d --scale api=5
docker compose exec nginx nginx -s reload
```

**Clean up:** `docker compose down -v`

| Service | Role | Exposed |
|---|---|---|
| `nginx` | Load balancer | `8080` |
| `api` | The app (scaled, 0.5 CPU each) | none (internal only) |
| `mongo` | Auction data | none |
| `redis` | Shared state | none |

Redis keys: `demo:counter`, `session:<token>` (15 min TTL), `lock:cleanup-job`, `lock:report`, plus the Socket.IO adapter channels.

## API reference
Base `http://localhost:8080`.

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/whoami` | Which instance answered (`instance`, `pid`, `uptimeSec`) |
| GET | `/api/counter/memory` | Per-process counter (the bug) |
| GET | `/api/counter/redis` | Shared counter |
| DELETE | `/api/counter/redis` | Reset the shared counter |
| POST | `/api/session/memory/login` | Body `{ "username" }`, session kept in process memory (the bug) |
| GET | `/api/session/memory/me` | Header `Authorization: Bearer <token>` |
| POST | `/api/session/login` | Session kept in Redis |
| GET | `/api/session/me` | Header `Authorization: Bearer <token>` |
| POST | `/api/bids` | Body `{ "auctionId", "userId", "amount" }`, atomic bid plus broadcast |
| GET | `/api/auctions/:id` | Read an auction |
| POST | `/api/report` | Exclusive 3 s job, `409` if already running anywhere |
| GET | `/api/cpu?n=20000` | CPU-bound work for load tests (`n` capped at 200000) |
| GET | `/health/live` | Liveness |
| GET | `/health/ready` | Readiness (`503` when draining or a dependency is down) |

**Socket.IO events.** Client sends `join` (auction id). Server sends `hello { instance, socketId }`, `joined { auctionId, instance }` and `bid { auctionId, amount, bidderId, servedBy, at }`.

Seed auction id: `6710a1b2c3d4e5f678901234`.

## Guided experiments
| # | Do this | Expected result |
|---|---|---|
| 1 | Call `/api/whoami` six times | `instance` cycles across the replicas (round robin) |
| 2 | Call `/api/counter/memory` ten times, then `/api/counter/redis` ten times | Memory: erratic (`1, 1, 2, 1, 3...`). Redis: `1..10` in order |
| 3 | Log in via `/session/memory/login`, then call `/session/memory/me` repeatedly | About 2 of 3 calls return `401 No such session on THIS instance` |
| 4 | Same with `/session/login` and `/session/me` | Always works, from any instance |
| 5 | Reseed, then `npm run race` | Bids spread over all instances, and `final currentBid ... -> CORRECT` |
| 6 | Run `npm run ws` in 2 terminals, then `POST /api/bids` | **Both** clients print the bid, even from a different instance. Remove the `io.adapter(...)` line and only same-instance clients receive it |
| 7 | `docker compose logs -f api` | Every 10 s exactly one `[cleanup] RUNNING`, the rest `skipped`. Set `CLEANUP_USE_LOCK: "false"` to see every instance run it |
| 8 | Send `POST /api/report` twice at once | One `200` after about 3 s, the other an instant `409` |
| 9 | Scale to 5 and reload nginx | `whoami` now shows 5 instances. Forgetting the reload keeps stale routing |
| 10 | Run `npx autocannon -c 20 -d 20 http://localhost:8080/api/whoami` and `docker kill` one replica mid-run | Few or no non-2xx responses (passive failover plus retry) |
| 11 | `docker stop` one replica | Logs show draining, then exit. `/health/ready` on it returns `503` while draining |
| 12 | Check `db.serverStatus().connections` in mongo at idle and under load | Connections grow with replicas x pool size |

## Benchmark
```bash
docker compose up -d --scale api=1
docker compose exec nginx nginx -s reload
npx autocannon -c 30 -d 10 http://localhost:8080/api/cpu
# repeat with --scale api=3 and --scale api=5, reloading nginx each time
```
Record your results:

| Replicas | Req/sec | avg latency | p99 latency | Notes |
|---|---|---|---|---|
| 1 | | | | |
| 3 | | | | |
| 5 | | | | |

How to read it: each replica is limited to 0.5 CPU so scale-out is visible. Throughput should rise with replicas until you run out of host cores or hit a shared bottleneck (database, Redis, nginx itself). Numbers depend on your machine.

## Design decisions and trade-offs
- **Correctness lives in the database**, not in process memory. An in-process mutex stops protecting anything the moment there are two processes.
- **Redis for shared ephemeral state**, MongoDB for durable truth.
- **WebSocket-only transport** instead of sticky sessions. Stickiness pins users to an instance, gives uneven load, and loses sessions when that instance dies.
- **Run-once locks aren't released** and **mutex locks are**. The two jobs are different, so they use different patterns.
- **Readiness separate from liveness**, so a draining instance gets no new traffic without being restarted.
- **Pool size is configuration**, because replicas multiply it.
- **Twelve-factor habits:** config from the environment, logs to stdout, disposable processes, fast start and graceful stop.

## Known limitations
- Redis and MongoDB are single instances, which is a single point of failure. Production needs replication (Redis Sentinel/Cluster, a MongoDB replica set).
- nginx must be reloaded after scaling. Orchestrators (Kubernetes) handle discovery automatically.
- Lock TTLs can expire mid-work. Stronger guarantees need fencing tokens or Redlock. For scheduled jobs, prefer BullMQ job schedulers or a Kubernetes CronJob.
- Socket.IO `cors: '*'` and the simplistic sessions are demo-only. No TLS and no authentication on the endpoints.
- Redis pub/sub in the adapter is fire-and-forget, so a message published while a replica is disconnected is lost.

## Interview talking points
- **What does "stateless" actually mean?** No request may depend on data held in a particular process's memory. Everything needed comes from the request or from shared stores.
- **Sticky sessions: good or bad?** A crutch. They break on instance death and skew load. Prefer shared session storage or tokens, and use stickiness only when you must (for example long-polling).
- **How do you stop two instances running the same cron job?** A Redis `SET NX PX` slot lock, a scheduler stored in shared infrastructure (BullMQ schedulers), or a platform CronJob.
- **Why isn't an in-process mutex enough?** It only serializes within one process. Cross-process safety needs the database or a distributed lock.
- **Liveness vs readiness?** Liveness says "restart me", readiness says "don't send me traffic right now". A graceful shutdown flips readiness off, drains in-flight requests, then exits.
- **What's the next bottleneck after scaling the app tier?** The database and its connection limit, then shared caches. The levers are read replicas, sharding and smaller pools.
- **Why can nginx retry a GET but not a POST?** Replaying an already-sent non-idempotent request can apply it twice.

## Related projects
`Services_16` (service-to-service communication, REST vs gRPC) and `Events_15` (event-driven architecture).