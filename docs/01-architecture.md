# 01 — Architecture

*How a request physically flows through QiitaExplore, what state lives where, and why there are three different ways to talk to PostgreSQL.*

Prerequisites: [`00-orientation.md`](00-orientation.md) — in particular the two-Qiitas distinction.

---

## Deployment topology

There are two topologies in play, and confusing them wastes a lot of time. Both are current; they serve different purposes.

### Production (kl-remote → barnacle)

```mermaid
flowchart TB
    B["Browser"]
    CF["Cloudflare<br/>(browser TLS ends here)"]

    subgraph KL["kl-remote"]
        CFD["cloudflared<br/>(Cloudflare Tunnel)"]
        subgraph CA["Caddy :8081"]
            S["handle (everything else)<br/>file_server · frontend/"]
            P["handle /api/*<br/>reverse_proxy 127.0.0.1:5001"]
        end
        T["SSH tunnel<br/>127.0.0.1:5001 → barnacle"]
    end

    subgraph GU["barnacle · gunicorn 127.0.0.1:5001 — 4 workers × 2 threads"]
        direction TB
        W["<b>worker process</b> (×4, nothing shared)<br/>Flask app · _bg_executor(4)<br/>pg_pool(1,8) · header TTL memo"]
    end

    PGDB[("classic Qiita<br/>PostgreSQL")]
    SQ[("SQLite · DELETE journal<br/>projects.db on /ddn_scratch")]
    LIM[("SQLite<br/>login limiter")]
    NRP["NRP-Nautilus<br/>ellm.nrp-nautilus.io/v1"]
    ANT["Anthropic API"]
    CP["qiita-miint control plane<br/>QIITA_CONTROL_PLANE_URL"]

    B --> CF --> CFD --> CA
    S -.serves.-> B
    P --> T --> GU
    W -->|"study data · qiita_user (classic login)"| PGDB
    W -->|"whoami (qiita-miint login)"| CP
    W --> SQ
    W --> LIM
    W --> NRP
    W --> ANT
```

Cloudflare holds the public name and the browser's TLS. `cloudflared` on kl-remote keeps an outbound tunnel to Cloudflare and hands each request to Caddy on `:8081`. Caddy serves the static frontend itself and proxies `/api/*` to `127.0.0.1:5001`, which on kl-remote is the local end of an SSH tunnel to gunicorn on barnacle's loopback. The Caddyfile, the runbook and what has gone wrong with this path are in [`../DEPLOYING.md`](../DEPLOYING.md).

`start_barnacle.sh` launches Gunicorn with `-w 4 --threads 2 --worker-class gthread --timeout 120 --graceful-timeout 30`, bound to `127.0.0.1` only (since 2026-10-12 — this backend takes passwords, so only the local proxy or SSH tunnel may reach it). That is **4 processes × 2 threads = 8 concurrent requests**, and the `gthread` worker class is the reason several design decisions downstream look the way they do.

### Development (SSH tunnels)

The dev setup runs the backend on port **5002** on barnacle (the CLAUDE.md port convention: master → 5001, any other branch → 5002), forwarded to the developer's machine, with the frontend served locally. The committed `frontend/index.html` has no active `api-base` tag, so `frontend/js/utils.js` falls back to a relative `/api`, which is what production's same-origin path needs. A dev checkout points the page at the tunnel with `<meta name="api-base" content="http://127.0.0.1:5002/api">` as a local, uncommitted change; CI's `deploy-guards` job rejects an active tag. The tunnels are opened by hand: `Qiita/start_qiita_stack.sh`, which used to open them, was deleted on 2026-07-20. A forward tunnel lets the browser reach the backend. With the qiita-miint login on (the default, `QIITA_EXPLORE_LOGIN_METHODS`), QiitaExplore also calls a control plane's `whoami` once per qiita-miint sign-in, so a control plane running on the developer's laptop needs a **reverse** tunnel as well. A plain-HTTP tunnel endpoint for `QIITA_CONTROL_PLANE_URL` is refused at import unless `QIITA_CONTROL_PLANE_ALLOW_HTTP=true`, and that opt-in is only safe where no other local user can take the port over: email is the link to every account, so whoever answers `whoami` can open any of them ([`02-authentication.md`](02-authentication.md)). Barnacle is multi-user, so a dev backend that only needs classic login can set `QIITA_EXPLORE_LOGIN_METHODS=classic` instead.

If a diagram in these docs says `:8080`, it is drawing the nginx alternative below, not production.

### The nginx alternative, and its load-bearing settings

`nginx.conf` describes a single-host alternative to the production path: nginx on `:8080` serving the frontend from `location /` and proxying `location /api/` to gunicorn on the same machine. Production doesn't run it; its `root` is still the placeholder `/path/to/qiita_explore/frontend`. The file is short, and almost every line in the `/api/` block exists for SSE:

- `proxy_buffering off` — without it nginx accumulates the response and the browser receives the entire chat answer at once, after it finishes. This is the single most common "streaming is broken" cause.
- `proxy_request_buffering off` — same, for the request direction.
- `proxy_pass_header X-Accel-Buffering` — lets the backend's own `X-Accel-Buffering: no` header survive.
- `proxy_http_version 1.1` + `proxy_set_header Connection ""` — required for upstream keepalive.
- `proxy_read_timeout 120s` — must exceed the longest agent turn. It matches Gunicorn's `--timeout 120`.

> **Suspected hazard, unverified.** `gzip_types` includes `text/event-stream` with `gzip_min_length 1024`. gzip is a response-body filter that operates independently of `proxy_buffering`, and `gzip_min_length` keys off `Content-Length`, which a chunked SSE stream does not send. Whether this delays frames in practice has not been measured. If streaming is observed to stutter behind nginx while `proxy_buffering off` is confirmed set, remove `text/event-stream` from `gzip_types` first. Recorded here rather than fixed because it has not been reproduced.

---

## One app, no blueprints

`backend/run.py` is 51 lines and builds the entire application at module scope. There are **no Flask blueprints anywhere**. Routes register purely as import side-effects:

```python
app = Flask(__name__)
CORS(app, supports_credentials=True, origins=config.ALLOWED_ORIGINS)
register_auth_middleware(app)

_bg_executor = ThreadPoolExecutor(max_workers=4)
sys.modules.setdefault('run', sys.modules[__name__])

import routes.auth_routes    # noqa: F401 — registers @app.route decorators
import routes.study_routes
# ... seven more
```

Three things here are non-obvious:

**Import order is load-bearing.** Route modules do `from run import app` and `from run import _bg_executor`, so `app` and `_bg_executor` must exist before any route module is imported. That is why the imports sit at the bottom of the file with `# noqa: E402`, and why reordering them breaks the app.

**`sys.modules.setdefault('run', ...)` prevents a double import.** When `run.py` executes as `__main__`, it is registered in `sys.modules` under `__main__` only. A route module's `from run import app` would then import the file a *second* time — producing two Flask apps, two thread pools, and duplicate route registrations. Aliasing the module under `run` up front makes the second import a cache hit. This only matters in the `python run.py` dev path; under Gunicorn (`run:app`) the module is named `run` from the start.

**`sys.path` is forced.** The backend directory is inserted at position 0 before any local import, because the vendored Qiita environment manipulates `sys.path` and would otherwise shadow local modules named `config` or `store`.

**What this design costs.** No `url_prefix`, so every route repeats `/api/` in its path. No per-blueprint middleware, so all cross-cutting concerns live in the two global `before_request` hooks. No lazy route loading. At 76 routes across 9 modules this is manageable; the seam to introduce blueprints, if it is ever wanted, is the existing one-module-per-domain split.

---

## Per-worker vs. shared state

This is the section most likely to explain a confusing production observation.

Gunicorn forks 4 worker processes. **Nothing in Python memory is shared between them.** Each worker independently holds:

| Per-worker (×4, isolated) | Shared (single instance) |
|---|---|
| The Flask `app` object | The SQLite file (DELETE journal under `/ddn_scratch`, where both deployments keep it; WAL elsewhere; 30 s busy timeout — `backend/store/db.py`) |
| `_bg_executor` — its own `ThreadPoolExecutor(4)` | The classic Qiita PostgreSQL database |
| `pg_pool` — its own `ThreadedConnectionPool(1, 8)` | Anything persisted into SQLite cache tables |
| `_study_header_cache` — the in-process 1-hour TTL memo | |
| Any module-level state in `config`, `helpers`, `store` | |

The consequences are concrete:

- **The in-process header memo has an effective 4× miss rate.** A study header fetched and memoised while serving on worker 2 is still cold on workers 1, 3, and 4. Its 1-hour TTL is per-worker, and it is lost entirely on restart. This is why the SQLite-backed `study_detail_cache` exists alongside it — see [`03-data-access-and-caching.md`](03-data-access-and-caching.md).
- **Connection arithmetic is per-worker.** `PG_POOL_MAX_CONN=8` means up to **32** PostgreSQL connections across the four workers, before counting `sample_search`'s per-call pools. Raising the worker count multiplies this. See [`09-operations.md`](09-operations.md).
- **`_bg_executor` is 4 threads per worker, 16 total**, and background work submitted by one request is only ever visible to the worker that accepted that request.
- **Merge jobs run in the accepting worker's `_bg_executor`.** A worker restart mid-job orphans it; the job row stays `running` with nothing driving it.

---

## Request lifecycle

Every request passes through two `before_request` hooks before reaching a handler. Both are installed by `backend/helpers/auth_middleware.py :: register_auth_middleware`.

```mermaid
sequenceDiagram
    participant B as Browser
    participant F as Flask
    participant M1 as _load_session
    participant M2 as _require_auth
    participant H as Handler

    B->>F: request (Cookie: __Host-qe_sid, X-CSRF-Token)
    F->>M1: before_request #1
    Note over M1: OPTIONS → short-circuit
    M1->>M1: look up session by SHA-256(cookie)
    alt session invalid / expired / revoked
        M1-->>F: g.user_id stays None
    else session valid
        M1->>M1: login method switched off → revoke the session
        M1->>M1: classic sessions, every 5 min: re-read the account in qiita.qiita_user<br/>(password changed / gone / unverified → revoke all the account's sessions)
        M1->>M1: touch_session (throttled)
    end
    M1->>M2: g.user_id set (or None)
    Note over M2: endpoint in PUBLIC_ENDPOINTS? → pass
    alt no g.user_id
        M2-->>B: 401 authentication required
    else state-changing method, bad CSRF
        M2-->>B: 403
    end
    M2->>H: handler runs with g.user_id
    H-->>B: response
```

The details of each branch — why Qiita's database being unreachable returns 503 (after an hour's grace) without logging the user out, why the public allowlist matches exact endpoint names rather than path prefixes — are in [`02-authentication.md`](02-authentication.md).

---

## Module map

```
backend/
  run.py            app construction, route registration, _bg_executor
  config.py         env loading, LLM clients, model roster, prompts, auth config
  agent_harness.py  offline CLI driver for the agent loop

  routes/     9 modules, 76 routes — thin; parse, authorize, delegate, serialize
  helpers/    subsystem logic — the agent loop, tools, search, BIOM, auth, SSE
  services/   study_service.py (SQL builders), llm.py (regex query planner),
              relevance.py (scoring weights), browse_filters.py (browse facets)
  store/      SQLite access, one module per domain + a flat re-export facade
  tests/      unit · e2e · benchmarks
```

The intended layering is `routes → helpers/services → store`, and it mostly holds. Two observations worth knowing:

- **`store/__init__.py` is a flat re-export facade.** Most consumers write `from store import get_project` rather than `from store.crud import get_project`, which keeps the internal split (which has changed as files were divided to stay under the repo's line cap) invisible to them. Some import a submodule directly — e.g. `routes/auth_routes.py` and `helpers/auth_middleware.py` (`store.auth_store`), `helpers/chat_turn.py` and `helpers/chat_history.py` (`store.chat_turn_persist`), `routes/study_routes.py` and `config.py` (`store.crud`) — so those break if the split moves.
- **The 750-line-per-file cap is a repo convention**, stated in `CLAUDE.md` (500 until 2026-10-01). Several modules exist purely because of it — `artifact_routes.py` was split out of `merge_routes.py`, `global_chat_crud.py` out of `crud.py`, `merge_helpers.py` out of `merge_routes.py`. The first two carry a header comment saying so. If you are wondering why a module boundary looks arbitrary, this is usually why. Four files exceed the cap today, all in the frontend: `style.css` (1980 lines, TKT-114), `js/app_state.js` (1052, TKT-036), `js/app_render.js` (862, TKT-037) and `js/components.js` (813, TKT-038).

---

## Three ways to reach PostgreSQL

QiitaExplore reads classic Qiita's database through three distinct mechanisms. This is not redundancy — each exists for a specific reason, and one of them is being retired. (Login adds a small fourth pool, below the table.)

| Mechanism | Where | Why |
|---|---|---|
| **Vendored `qiita_db.sql_connection.TRN`** | 1 call site only | Legacy. A single shared psycopg2 connection wrapped in a transaction singleton. **Not thread-safe.** |
| **Shared pool — `pooled_fetchall`** | The majority of reads, and `artifact_graph` | `ThreadedConnectionPool(1, 8)`, lazily constructed. The default path. Since 2026-10-12: `connect_timeout=5` and TCP keepalives, so a silent Postgres can't pin request threads on connect; no `statement_timeout` yet (TKT-103). |
| **Per-call pools** | `sample_search` | Needs its own `statement_timeout`, and fans out across many threads at once. |

**Account reads for login** (`helpers/qiita_accounts.py`) have their own `ThreadedConnectionPool(1, 4)` per worker (one kept open for reuse): read-only transactions, 5-second connect and statement timeouts, and a circuit breaker (3 failures → 30 s fail-fast), so a silent Postgres can't pin the login path or the per-request session re-check.

### Why `TRN` is a problem

`TRN` is Qiita's own transaction object: one process-wide connection, mutated by `TRN.add()` / `TRN.execute()`. Under `gthread`, two threads in the same worker handling two requests will interleave statements on that one connection. The failure mode is not a clean exception — it is one request receiving another's rows.

Exactly **one live call site remains**: `backend/helpers/sample_search.py :: _get_candidate_ids`, the candidate-study lookup. (The single-sample metadata fetch behind `backend/routes/study_routes.py` now goes through the shared pool, in `backend/helpers/study_samples.py :: fetch_sample_fields`.)

Every other mention of `TRN` in the backend is that module's import or a docstring in `pg_pool.py`, `artifact_graph.py`, or `sample_search.py` explaining why *that* module deliberately avoids it. Removing this call, and the vendored `qiita_core` config that `pg_pool.py`, `qiita_accounts.py` and `sample_search.py` still read their connection settings from, is the real scope of TKT-007 — see [`11-roadmap.md`](11-roadmap.md).

### The shared pool, and why it is lazy

`backend/helpers/pg_pool.py :: get_pool` builds its `ThreadedConnectionPool` behind double-checked locking, on first use. The laziness is deliberate and important: **Gunicorn forks its workers after importing the application.** A pool constructed at import time would be created in the parent process, and every forked child would inherit copies of the same file descriptors — multiple processes writing to one socket. Building on first use guarantees each worker opens its own connections post-fork.

`pooled_fetchall(sql, params)` runs in autocommit and always returns the connection in a `finally` block.

### Per-call pools

`sample_search` opens a **fresh `ThreadedConnectionPool` per call**, with `options="-c statement_timeout=…"` baked into the connection string from `SAMPLE_SEARCH_PROBE_TIMEOUT_MS` (default 15000 ms), and closes it in a `finally`. That looks wasteful until you consider what it does: fan out up to 16 concurrent per-study probes, each of which must be individually killable at 15 seconds without affecting anything else in the worker. A shared pool cannot carry a per-call statement timeout, and borrowing 16 connections from a pool sized 1–8 would deadlock.

`artifact_graph` borrows one shared-pool connection for its five queries. It used to open its own connection per call, which added to the connections QiitaExplore held on Qiita's database (100 slots, shared with Qiita itself); running out of slots is what left study graphs empty on 2026-11-01.

---

## Concurrency hazards

Worth holding in mind when changing anything in this area:

- **SSE generators must not hold a pooled connection across a `yield`.** A chat stream can stay open for a minute or more; a connection held for its duration is a connection removed from a pool of 8. The current code fetches, releases, then streams — preserve that ordering.
- **`ThreadPoolExecutor(≤16)` inside a `gthread` worker thread.** A sample search running on one of a worker's 2 request threads spawns up to 16 more. With both request threads searching, that worker holds ~34 threads. The bound that keeps this survivable is the per-call pool plus the overall `as_completed` budget, not the OS.
- **Background work is fire-and-forget and unobserved.** Project enrichment and preload are submitted to `_bg_executor` and their futures are usually dropped. Exceptions inside them surface only in logs.
- **`store` bootstraps at import.** Importing anything from `store` creates and migrates the SQLite database as a side effect. `start_barnacle.sh` runs it once in the parent process (`python -c "import store.db"`) before gunicorn starts, so four workers don't race on a fresh file; it then runs again, harmlessly, as each worker imports `store`. There is no separate migration command.

---

*See also: [`02-authentication.md`](02-authentication.md) for the middleware in detail · [`03-data-access-and-caching.md`](03-data-access-and-caching.md) for what sits on top of the connection layer · [`09-operations.md`](09-operations.md) for capacity arithmetic and failure modes · [`appendix-d-configuration.md`](appendix-d-configuration.md) for pool and timeout settings.*
