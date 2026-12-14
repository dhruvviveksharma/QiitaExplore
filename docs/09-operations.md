# 09 — Operations

*How to start the backend, what the two deployment topologies actually look like, and what each failure presents as before you know its cause.*

Prerequisites: [`01-architecture.md`](01-architecture.md) — the process model and per-worker isolation. Almost every number in this chapter is a consequence of that model.

> **Scope.** This chapter covers **running and diagnosing** a deployment that already exists. First-time setup — creating the conda environment, `pip install`, writing the Qiita config file — belongs to [`../INSTALL.md`](../INSTALL.md) and is not repeated here. If nothing has ever run on this host, start there and come back.

---

## Starting the backend

There is one supported way to start it:

```bash
bash qiita_explore/start_barnacle.sh
```

This is a repo convention stated in `CLAUDE.md`, not a preference. **Do not run `python run.py`, and do not run Flask's development server.** `run.py`'s `__main__` block exists and will start a single-process Flask server on `0.0.0.0:5001` — every interface, not gunicorn's loopback — and it is a debugging vestige. A backend started that way has one process instead of four, no `gthread` worker class, no request timeout, and a set of cache and pool behaviors that will not match anything described in these docs. Bugs reproduced under it are not evidence about production.

### What the script does before exec'ing gunicorn

`qiita_explore/start_barnacle.sh` is short, runs under `set -euo pipefail`, and does these things in order:

1. `cd`s into `backend/` — the working directory matters, because relative artifact paths resolve against it when `QIITA_BASE_DATA_DIR` is empty.
2. Sources `qiita_explore/detect_env.sh`, which maps the git branch to a port and a data root: `master` → deployment on 5001, anything else (detached HEAD included) → dev on 5002, with `QE_DATA_ROOT=/ddn_scratch/d4sharma/QiitaExploreDB/<deployment|dev>`.
3. Activates the `qiita-web` conda environment.
4. `export`s `QIITA_CONFIG_FP` — **unconditionally**, to a hardcoded absolute path (`/home/d4sharma/qiita-web/qiita_config.cfg`). See the hazard note below.
5. `export`s `QIITA_EXPERIMENT_DB_PATH`, defaulting to `$QE_DATA_ROOT/projects.db`, and `MERGE_RESULTS_DIR`, defaulting to `$QE_DATA_ROOT/merge_results`, and `mkdir -p`s both. These two *are* overridable — they use `${VAR:-default}`.
6. Runs `python -c "import store.db"` once, in this parent process, so the SQLite schema is created and migrated before any worker starts.
7. Creates the sign-in key if it doesn't exist (`python -c "from helpers import login_crypto; login_crypto.load_key()"`; see [`02-authentication.md`](02-authentication.md#secrets-sealed-in-the-browser)), so the workers only ever read it.
8. `exec`s gunicorn.

> **`QIITA_CONFIG_FP` cannot be overridden from the environment.** Unlike the SQLite and merge-results paths, it is a plain `export` with no `:-` fallback, so a value you set in your shell or in a systemd unit is silently discarded. On a host that is not the original barnacle account, this path does not exist: each worker's import of `helpers/pg_pool.py` loads the vendored `qiita_core` config, whose `open()` raises `FileNotFoundError`, so no worker boots. Editing the script is currently the only way to point it elsewhere. (Leaving the variable *unset* — running `run.py` or a script by hand — is worse: `qiita_core/configuration_manager.py` silently falls back to its test config, `localhost` / `qiita_test`; TKT-113.)

Note what the script does **not** do: it does not read `qiita_explore/.env`. That file is loaded later, by `backend/config.py` at import time, inside each worker. See [Configuration](#configuration).

### The gunicorn flags, and why each one is there

```
gunicorn -w 4 --threads 2 -b 127.0.0.1:$QE_PORT \
  --timeout 120 --graceful-timeout 30 \
  --worker-class gthread --log-level info run:app
```

| Flag | Why it is set to this |
|---|---|
| `-w 4` | Four forked worker processes. Every in-process cache and connection pool is multiplied by this number — see [Capacity](#capacity). |
| `--threads 2` | Two request threads per worker, so **8 concurrent requests** total. Chat requests hold a thread for the whole stream, which is what makes this number matter. |
| `--worker-class gthread` | Required for `--threads` to mean anything. It is also the reason the vendored `TRN` transaction singleton is a hazard: two threads in one worker share it. |
| `-b 127.0.0.1:$QE_PORT` | Loopback only (since 2026-10-12; it was `0.0.0.0`). This backend takes Qiita passwords, so only a proxy or SSH tunnel on the same host may reach it. `QE_PORT` is 5001 on `master`, 5002 otherwise (`detect_env.sh`). |
| `--timeout 120` | Gunicorn kills a worker whose request has not completed in 120 s. |
| `--graceful-timeout 30` | On restart, workers get 30 s to finish in-flight work before `SIGKILL`. |
| `--log-level info` | Gunicorn's *error* log level. It does not enable an access log — see [Logging](#logging-and-observability). |

**`--timeout 120` versus SSE.** This is a whole-request timeout, and an SSE chat stream *is* one request. A turn that takes longer than 120 seconds — a slow model, an agent loop that runs all seven tool rounds (`helpers/agent.py :: stream_agent`, `max_iters=7`) with a deep sample search in the middle — has its worker killed mid-stream. The browser sees a truncated stream, not an error message, because the SSE `done` event never arrives. nginx's `proxy_read_timeout 120s` is set to match; the two numbers are meant to move together, and raising one without the other converts a clean cut into a confusing one.

Note that gunicorn's `--timeout` is a *worker liveness* check, not a wall-clock request budget in the usual sense, but for a synchronous streaming response the practical effect is the same: exceed it and the worker is recycled.

**`--graceful-timeout 30` versus background work.** This is the more damaging of the two. On restart a worker has 30 seconds to drain, and two kinds of work do not survive:

- **In-flight streams** longer than 30 s are cut. The client sees a partial answer.
- **Background merge jobs are orphaned.** A merge runs inside the accepting worker's `_bg_executor`, not in a separate process or queue. When that worker exits, the job's `conda run` subprocess and the thread waiting on it are gone, but the `merge_jobs` row was already set to `running` and **nothing will ever move it off that state**. There is no reaper, no heartbeat, and no startup scan for stale jobs. See [Failure modes](#failure-modes).

A restart is therefore never free while a merge is running. Check for `running` jobs before recycling if you can.

### Restarting, and what a restart costs

There is no zero-downtime story here. `start_barnacle.sh` ends in `exec gunicorn`, so the shell process *is* gunicorn and the ordinary stop-then-start is: stop that gunicorn, then re-run the script, or `systemctl restart` where the backend runs as a unit. On barnacle, production (5001) and dev (5002) run side by side, so never `pkill -f gunicorn` — stop only the one you mean, by the master PID that `ss -ltnp` shows on its port ([`../DEPLOYING.md`](../DEPLOYING.md)).

Four things are lost or degraded on every restart, in rough order of how much they matter:

- **Running merge jobs are orphaned** — permanently stuck in `running`, as above. This is the only *irrecoverable* loss.
- **In-flight streams past the 30-second graceful window are cut**, and the client sees a truncated answer rather than an error.
- **Every in-process cache goes cold.** The per-worker study-header memo (`_STUDY_HEADER_TTL_SECONDS = 3600`) is a plain dict and does not survive. All four workers start cold and repopulate independently, so the first minutes after a restart put noticeably more load on PostgreSQL than steady state.
- **Connection pools are rebuilt lazily.** `get_pool` constructs on first use rather than at import — deliberately, because gunicorn forks after import and an inherited pool would share sockets across processes. The first request into each worker pays the connect cost.

What *does* survive is everything in SQLite: sessions, projects, chats, and the `study_detail_cache` and `biom_sample_cache` layers. Users stay logged in across a restart; only unverified in-flight work is lost. (The first boot after the 2026-10-12 classic-login change runs the `users` migration, and it leaves sessions alone: `store/db.py :: _migrate_users_to_email_v1`.)

Schema migration needs no separate step — importing anything from `store` bootstraps and migrates the SQLite database as an import side effect (`store/db.py :: _bootstrap`). `start_barnacle.sh` does that first in the parent process (`python -c "import store.db"`, under `set -e`), and each worker's import repeats it, finding the work done. A migration failure therefore stops the script before gunicorn starts, with its traceback in the script's output.

---

## The two topologies

Production and development are both current. Confusing them wastes a great deal of time. [`01-architecture.md`](01-architecture.md) has the diagrams; this section covers only what an operator needs to act on. A single-host nginx setup is documented as an alternative.

### Production — Cloudflare → Caddy on kl-remote → SSH tunnel → gunicorn :5001

The public path is the one in [`../DEPLOYING.md`](../DEPLOYING.md), which also has the runbook, the `Caddyfile` and the bugs hit standing it up. Cloudflare hands each request over a Cloudflare Tunnel (`cloudflared` on kl-remote) to **Caddy on kl-remote:8081**. Caddy serves the static frontend (`file_server`) and proxies `/api/*` to `127.0.0.1:5001` on kl-remote, the local end of an SSH tunnel to barnacle, where gunicorn listens on **127.0.0.1:5001**. Frontend and API are same-origin, which is why an empty `QIITA_EXPLORE_ALLOWED_ORIGINS` is the correct production value.

The port map is small enough to hold in your head:

| Port | Listener | Reached by |
|---|---|---|
| `8081` on kl-remote | Caddy | `cloudflared`, on the same host — both the frontend and `/api/` |
| `5001` on kl-remote | the SSH tunnel's local end | Caddy's `reverse_proxy` |
| `5001` on barnacle | gunicorn, bound `127.0.0.1` | the SSH tunnel |
| — | classic Qiita PostgreSQL | each worker's pools, credentials from `QIITA_CONFIG_FP` — study data, and the `qiita.qiita_user` reads behind classic login |
| — | qiita-miint control plane | `QIITA_CONTROL_PLANE_URL` (`https://`) — one `whoami` per qiita-miint sign-in |

Set `QIITA_EXPLORE_PUBLIC_ORIGIN` to the exact origin browsers load the page from (scheme, host and port as the browser sees them); without it, login and connect refuse with 503.

### Alternative — nginx :8080 → gunicorn :5001

`qiita_explore/nginx.conf` describes a single-host setup: nginx terminates on **8080**, serves the static frontend from `location /`, and proxies `location /api/` to gunicorn on **127.0.0.1:5001**, on the same host, through an upstream block with `keepalive 32`. The [nginx settings](#nginx-settings-that-are-required-not-incidental) below apply only when nginx is the proxy; for Caddy's streaming setting (`flush_interval -1`), see [`../DEPLOYING.md`](../DEPLOYING.md).

One thing must be edited before `nginx.conf` works anywhere: `location /` has `root /path/to/qiita_explore/frontend;` — a literal placeholder. Deployed unchanged, every API call succeeds and every page load 404s.

### Development — SSH tunnels and port 5002

The dev topology runs the backend on **5002** on barnacle, and the frontend from a static server on the Mac at `:5503`. One tunnel connects them:

| Direction | Kind | Mapping | Carries |
|---|---|---|---|
| Browser → backend | **forward** | `Mac:5002 → barnacle:5002` | All API traffic from the developer's browser, including login |

Classic login reads classic Qiita's Postgres from barnacle directly, so it needs no tunnel of its own. The dev `.env` must list the page's exact origin (e.g. `http://127.0.0.1:5503`) in `QIITA_EXPLORE_ALLOWED_ORIGINS`, or every login and connect gets 403 `origin not allowed`. The qiita-miint login needs the backend to reach a control plane for `whoami`. `Qiita/start_qiita_stack.sh` (in the sibling Qiita repo) also starts a **reverse** tunnel (`barnacle:18080 → Mac:8080`) to one on the Mac, but that is plain HTTP on barnacle's loopback. `config.py` refuses it unless `QIITA_CONTROL_PLANE_ALLOW_HTTP=true`, and on multi-user barnacle that opt-in isn't safe: while the tunnel is down, any other user can bind the port and answer `whoami` for any email. Point a dev backend at an `https://` control plane, or run it with `QIITA_EXPLORE_LOGIN_METHODS=classic`.

The committed `frontend/index.html` has no active `api-base` override, so `js/utils.js` falls back to the relative `/api`; the override is only a commented-out example. A dev frontend on another origin adds `<meta name="api-base" content="http://127.0.0.1:5002/api">` locally and never commits it: CI's `deploy-guards` job (`.github/workflows/qiita-ci.yml`, on pushes and pull requests to `master`) fails if `index.html` has an active tag.

The forward tunnel fails visibly: the browser cannot reach the API at all, so the failure announces itself on the first request rather than presenting as a degraded auth state.

---

## nginx settings that are required, not incidental

`qiita_explore/nginx.conf` is under forty lines, and nearly every directive in the `/api/` block exists because of SSE. Treat this as a list of things that must not be "cleaned up".

| Directive | Why it exists | Symptom if wrong or missing |
|---|---|---|
| `proxy_buffering off` | nginx would otherwise accumulate the response body and forward it once complete. | The chat answer appears **all at once** at the end, after a long pause. The single most common "streaming is broken" cause. |
| `proxy_request_buffering off` | Same, for the request direction. | Uploads and large request bodies buffer before the app sees them; delayed request start. |
| `proxy_read_timeout 120s` | Must be ≥ gunicorn's `--timeout 120` so the proxy is not the thing that cuts a long turn. | A long agent turn is severed by nginx with a 504 before gunicorn has any say. |
| `proxy_connect_timeout 10s` | Bounds how long nginx waits to reach a gunicorn that is restarting. | Requests hang for the default (60 s) during a restart instead of failing fast. |
| `proxy_http_version 1.1` | HTTP/1.0 has no chunked transfer encoding and no keepalive. | Streaming does not work at all; the `keepalive 32` upstream block is ignored. |
| `proxy_set_header Connection ""` | Clears the inherited `close` header so upstream keepalive is used. | Connection churn against gunicorn — a new TCP connection per request. |
| `proxy_pass_header X-Accel-Buffering` | The app sets `X-Accel-Buffering: no` on every SSE response (`backend/helpers/request_utils.py`); without this nginx strips it. | Loses the app's own anti-buffering signal — a second line of defense, not the primary one. |

> **Unverified.** The `server` block sets `gzip on` with `gzip_types application/json text/event-stream text/plain` and `gzip_min_length 1024`. gzip is a **response-body filter that runs independently of `proxy_buffering`**, so `proxy_buffering off` does not exempt a stream from it, and `gzip_min_length` keys off `Content-Length` — which a chunked SSE response does not send. Whether this actually delays frames in this deployment **has not been measured**, and no stutter has been attributed to it. It is recorded rather than fixed for that reason. If streaming is observed to stutter while `proxy_buffering off` is confirmed present, **removing `text/event-stream` from `gzip_types` is the first thing to try**, before investigating the app.

---

## Configuration

The full table of every variable — defaults, consumers, whether a restart is needed — is [`appendix-d-configuration.md`](appendix-d-configuration.md). This section covers only what an operator has to get right, and the one gotcha that costs the most time.

### Configuration comes from a `.env` **file**, not from the shell

`backend/config.py` calls `load_dotenv()` at module import. python-dotenv walks up from `config.py`'s directory and finds **`qiita_explore/.env`**. The backend runs under gunicorn as a service and inherits essentially nothing from the shell you were sitting in.

The consequences, stated plainly:

- `export FOO=bar` in your terminal does nothing to the running backend. Neither does `~/.bashrc`.
- To change a setting: **edit `qiita_explore/.env`, then restart gunicorn.** There is no reload endpoint and no file watcher, because `config.py` binds every value to a module-level name at import.
- The only variables that legitimately live in the shell are the three `start_barnacle.sh` exports itself (`QIITA_CONFIG_FP`, `QIITA_EXPERIMENT_DB_PATH`, `MERGE_RESULTS_DIR`).
- `Qiita/barnacle_backend_env.sh` existed precisely because of this: it pinned the qiita-miint control-plane variables (`https://qiita-miint.ucsd.edu` for both) into the `.env` file and deleted `QIITA_LOGINROCKET_URL`. Those variables are live again for the qiita-miint login, and `QIITA_CONTROL_PLANE_URL` is now required (`https://`). But the script leaves a secret-bearing backup on every run (TKT-045), so edit `.env` by hand until that is fixed.

One wrinkle: an Anthropic key stored in the SQLite `meta` table (written before 2026-10-12) still overrides `ANTHROPIC_API_KEY` — see appendix D.

### The operational subset — what must be set for a healthy boot

| Variable | If missing |
|---|---|
| `QIITA_CONFIG_FP` | Unset: the vendored config manager (`qiita_core/configuration_manager.py`) silently falls back to its test config (`localhost` / `qiita_test`), so there is no error, just the wrong database (TKT-113). `start_barnacle.sh` always sets it; pointing at a missing file raises `FileNotFoundError` instead. |
| `OPENAI_API_KEY` or `API_KEY` | `config.py` builds the OpenAI client at import, and it raises `OpenAIError` without a key, so the backend doesn't boot (and unit-test collection fails). |
| `QIITA_EXPLORE_PUBLIC_ORIGIN` | Every login and connect answers 503 "Login is not configured on this server." (In dev, `QIITA_EXPLORE_ALLOWED_ORIGINS` serves instead.) |
| `QIITA_CONTROL_PLANE_URL` | With the qiita-miint login on (the default), `config.py` raises `ValueError` at import — the backend won't start. A plain `http://` value does the same unless `QIITA_CONTROL_PLANE_ALLOW_HTTP=true`. |
| `QIITA_EXPLORE_LIMITER_DB` | Not fatal: the login limiter falls back to a file in the system temp directory. Set it to a path on local disk. |
| `QIITA_BASE_DATA_DIR` | Artifact paths resolve relative to gunicorn's working directory. Fails later as "file not found", far from the cause. |

`QIITA_EXPLORE_CLIENT_IP_HEADER` must stay **unset** until the proxy in front of gunicorn overwrites that header with the real client IP from a trusted source — otherwise anyone can forge it. See [`appendix-d-configuration.md`](appendix-d-configuration.md#env-QIITA_EXPLORE_CLIENT_IP_HEADER).

### Two requirements files, and which one is authoritative

`qiita_explore/requirements.txt` is what [`../INSTALL.md`](../INSTALL.md) installs. It uses **ranges** (`flask>=2.2,<2.3`, `openai>=1.40,<3.0`, `psycopg2-binary` unpinned).

`qiita_explore/requirements.prod.txt` covers the same dependency set with **mixed pins**: exact for some (`Flask==2.2.5`, `numpy==1.26.4`, `anthropic==0.116.0`, `bcrypt==4.3.0`), still ranges for `python-dotenv`, `openai`, `httpx`, `cryptography` and `gunicorn`, and `psycopg2-binary`, `redis` and `biom-format` unpinned, as in dev. Every exact prod pin falls inside dev's range spec — the two files are currently in sync, with no package present in one but missing from the other. (There is no `pandas` dependency in either file.)

Nothing in the start scripts selects between them. CI installs `requirements.txt` plus `backend/tests/requirements.txt` on Python 3.9 (`.github/workflows/qiita-ci.yml`, the `test` job), so it never checks the prod file. Which one a host has installed is a property of how that host was built, not of the repo. A consequence worth knowing before debugging a version-shaped problem: a fresh environment built from `requirements.txt` today will not necessarily match a host built from it six months ago. The two files are kept in sync by hand, so re-verify they still match before trusting this section — when a bug reproduces on one host and not another, `pip freeze` on both is the fastest discriminator.

Neither file installs `qiita-files` (or anything else from a GitHub URL) any more.

---

## Logging and observability

### What is emitted, and where it lands

`backend/run.py` calls `logging.basicConfig(level=logging.INFO)` with the format `%(asctime)s [%(levelname)s] %(name)s: %(message)s`, then forces the root logger to `INFO`. Twenty-six backend modules take a `logging.getLogger(__name__)`, so the module name in each line tells you the subsystem.

`basicConfig` installs a `StreamHandler` on stderr, and gunicorn's own error log also goes to stderr. Both therefore land in the same place — journald if the backend runs as a systemd service, or wherever stderr was redirected if it was launched by hand.

One log goes elsewhere. `helpers/turn_log.py` writes the agent's per-turn lifecycle (`turn_start`, `tool_fail`, `max_rounds_exhausted`, `turn_done`, …) as one pipe-delimited line per event, keyed by `chat=<id>`, to a file: `agent_turns.log` next to the SQLite database, or `AGENT_TURN_LOG_FP`. Its logger (`agent.turns`) doesn't propagate, so these lines never reach stderr. The file is append-only and never rotated.

There is **no access log.** `--log-level info` sets the *error* log level; gunicorn's access log is off unless `--access-logfile` is passed, and `start_barnacle.sh` does not pass it. Per-request lines — status codes, paths, durations — do not exist. Adding `--access-logfile -` is the change to make if you need them.

### Useful things to grep for

Log messages carry stable bracketed prefixes, which is the closest thing this system has to structured logging:

| Grep for | Tells you |
|---|---|
| `[agent_start]` | An agent turn began: model, resolved model, deep-search flag, and whether stored turns are replayed (`replay=`). |
| `[timing] tool=` | Per-tool-call elapsed seconds and result size. The main latency signal. |
| `[search_studies]` | Keyword counts, explicit data types, limit and PI veto; then expanded keywords, text-hit count, sample-hit count, final merged count. Five INFO lines per search — the whole search pipeline (`helpers/agent_tools.py`). |
| `[sql] rows_returned=` | Row count from the study-search query. |
| `[merge:<job_id>]` | Merge subprocess stdout (INFO) and stderr (WARNING), plus `job failed` with a traceback. |
| `Qiita account lookup failed` | A login or session re-check couldn't read `qiita.qiita_user` (the exception type follows; never the email or password). Three in a row open the per-worker circuit breaker for 30 s. |
| `sealed sign-in unavailable` | The sign-in key or the limiter's SQLite file (`QIITA_EXPLORE_LIMITER_DB`, which also records used sign-in challenges) couldn't be used while opening a sealed envelope; both logins answer 503 "Sign-in is unavailable right now — try again shortly." until it can. A broken limiter file shows up here first. |
| `login limiter unavailable` | The limiter file failed later, at a classic login's attempt reservation (for example, its lock held past the 1-s busy timeout); that login answers 503 "Qiita's user database is unreachable — try again shortly." |
| `login refused: set QIITA_EXPLORE_PUBLIC_ORIGIN` | No login origin is configured; every login answers 503. |
| `hit max_iters` | An agent turn used all seven tool rounds (`max_iters=7`) without concluding. |
| `probe study=... failed` | A single sample-search probe failed or timed out. Expected occasionally; a flood is not. |

### What is not observable

This should be read as a list, not a footnote, because it bounds what any incident response can accomplish:

- **No metrics.** No counters, no histograms, no Prometheus endpoint. Request rates, error rates, and latency percentiles are not recorded anywhere. The `[timing]` log lines are the only latency data that exists, they cover tool calls only, and reading them means parsing text.
- **No tracing.** No request IDs. Two concurrent chats interleave their log lines with nothing to separate them beyond the study or chat IDs that happen to appear in some messages.
- **No health endpoint.** There is no `/healthz`, no readiness probe, and no liveness check the app itself answers.
- **`/api/systems` is not a health check.** `backend/routes/study_routes.py :: api_systems` fans out across a thread pool and sends a real one-token `"Hi"` completion to **every model in `ALLOWED_MODELS`** with a 15-second per-model timeout, reporting `ok`/`down` and a latency figure for each. It probes the *LLM providers*, not this application — it will report every model `ok` on a backend whose PostgreSQL is unreachable. It also requires an authenticated session (it is not in `PUBLIC_ENDPOINTS`), so it cannot serve as an unauthenticated liveness probe, and each call costs one upstream request per model.
- **Background work is unobserved.** Project enrichment, preload, and merges are submitted to `_bg_executor` with their futures dropped. Exceptions surface only as log lines.
- **Queue depth is invisible.** When all 8 request slots are busy, the ninth request waits in the kernel's listen backlog. Nothing counts or reports that wait, so saturation presents to users as unexplained slowness with no corresponding signal on the server.
- **The data layer degrades silently by design.** `qiita_fetch :: _qiita_fetch` catches exceptions, logs each with `logger.exception` (`_qiita_fetch failed: …`), and returns a caller-supplied default; `artifact_graph :: fetch_artifact_graph` logs and returns `None` (shown as an empty graph, never cached). A persistent upstream problem presents in the UI as *missing data*, not as an error. See [`03-data-access-and-caching.md`](03-data-access-and-caching.md).
- **`AGENT_DEBUG` does not affect the backend.** It is read only by `backend/agent_harness.py`, the offline CLI driver, where it raises that process's log level to `DEBUG`. Setting it in the backend's `.env` changes nothing. To get agent-loop detail out of a running gunicorn you must raise the root level in `run.py` and restart.

### Verifying a deployment by hand

Because there is no health endpoint, "is it up and correct?" is a manual sequence. Each step exercises a different dependency, and they are ordered so the first failure names the layer:

1. **Process and port.** `curl -s http://127.0.0.1:5001/api/auth/me` on the backend host — expect `{"anonymous":true,"login_methods":["classic","miint"],"qiita_url":"https://qiita.ucsd.edu"}`. This endpoint is public, so it needs no session, and it proves gunicorn is up and `config.py` imported. (Gunicorn listens on loopback only, so run this on the backend host.)
2. **Through the proxy.** Same request through the proxy: the public URL in production, or `:8080` under nginx. A difference between the two isolates the proxy path (in production: Cloudflare, Caddy or the SSH tunnel).
3. **Authentication end to end.** Complete one real login in a browser with a real classic-Qiita account, and one with a qiita-miint token for the same email; both must reach the same workspaces. A 503 "Qiita's user database is unreachable" points at PostgreSQL or `QIITA_CONFIG_FP` (or, less often, the limiter file's lock); a 503 "Sign-in is unavailable right now" at the sign-in key or the limiter file; a 503 "Qiita-Miint is unreachable" at `QIITA_CONTROL_PLANE_URL`; a 503 "Login is not configured on this server." at `QIITA_EXPLORE_PUBLIC_ORIGIN`; a 403 "origin not allowed" at that value not matching the page's origin exactly.
4. **PostgreSQL.** Hit any study-listing endpoint with that session and confirm rows come back. A failure here degrades to *empty results* rather than an error, so an empty grid is the symptom to watch for.
5. **Streaming.** Send one chat message and watch it render token by token rather than in a single block. This is the only check that covers the proxy's buffering settings (the nginx SSE directives, or Caddy's).

In the dev topology, run step 1 against `http://127.0.0.1:5002` through the forward tunnel.

---

## Failure modes

The centerpiece. Symptoms are listed as they present to a user or an operator, not as they are caused.

| Symptom | Likely cause | Where to look | Fix |
|---|---|---|---|
| **Chat answer arrives all at once** after a long pause, instead of streaming | The proxy buffering the response — nginx here; for production's Caddy, see `flush_interval -1` in [`../DEPLOYING.md`](../DEPLOYING.md) | `nginx.conf` `/api/` block | Confirm `proxy_buffering off` and `proxy_request_buffering off` are present and that the running config is the one on disk (`nginx -T`). If both are set, next suspect is the gzip/SSE item above — remove `text/event-stream` from `gzip_types` and retest. |
| **Login fails with 503 "Qiita's user database is unreachable"** | Classic Qiita's PostgreSQL can't be read for the account lookup (down, slow past the 5-s timeouts, wrong `QIITA_CONFIG_FP`), or the per-worker circuit breaker is open after 3 failures. The same text is also returned when the login limiter's attempt reservation fails (`routes/auth_routes.py :: api_auth_login`) | Logs for `Qiita account lookup failed`, or for `login limiter unavailable` | Fix connectivity (for the limiter, see its row below); the breaker closes by itself 30 s after it opened. Existing sessions keep working for up to an hour since their last good re-check. |
| **Login fails with 503 "Login is not configured on this server."** | Neither `QIITA_EXPLORE_PUBLIC_ORIGIN` nor `QIITA_EXPLORE_ALLOWED_ORIGINS` is set | Logs for `login refused: set QIITA_EXPLORE_PUBLIC_ORIGIN` | Set `QIITA_EXPLORE_PUBLIC_ORIGIN` in `.env` and restart. |
| **Login fails with 403 "origin not allowed"** for everyone | The page's origin doesn't exactly match `QIITA_EXPLORE_PUBLIC_ORIGIN` / `QIITA_EXPLORE_ALLOWED_ORIGINS` (scheme, host and port all count), or a `Sec-Fetch-Site` other than `same-origin` (`same-site` passes only for a dev origin) | The browser's request `Origin` header vs. the `.env` | Set the exact origin the browser shows. |
| **Both logins fail with 503 "Sign-in is unavailable right now — try again shortly."** | The login limiter's SQLite file can't be used — unwritable, locked, or owned by another user / group- or world-writable (it refuses those on purpose). Both logins use it while opening the sealed envelope, to record the challenge as used, so it fails there first. (The sign-in key being unusable gives the same answer.) | Logs for `sealed sign-in unavailable` (or `login limiter unavailable`, when only the classic login's later reservation fails); `QIITA_EXPLORE_LIMITER_DB` and its folder's owner and mode | Point it at a path on local disk in a folder only the backend's user can write. The limiter fails closed by design. |
| **"Too many attempts — try again in N minutes."** (429) | The per-email delay (after 5 attempts in 15 min) or, with a client-IP header, the per-client block (30 failures in 15 min) | — | Wait it out. The user's usual browser (known-device cookie) skips both limits, for up to 10 attempts in a row without a success. |
| **Every request suddenly 503 "Qiita's user database is unreachable"**, including `/api/auth/me` | Qiita's database has been unreachable for over an hour since those sessions' last good re-check | Logs for `Qiita account lookup failed` | Restore connectivity; sessions resume without logging in again. Logout still works meanwhile. |
| **All users appear logged out at once** | SQLite store was replaced/moved, `AUTH_SESSION_ABSOLUTE_TTL_SECONDS` was shortened, or a login method was switched off in `QIITA_EXPLORE_LOGIN_METHODS` (each of its sessions is revoked on its next request; production's pre-2026-10 sessions are qiita-miint ones). The 2026-10 `users` migration does **not** revoke sessions. | `QIITA_EXPERIMENT_DB_PATH`; `QIITA_EXPLORE_LOGIN_METHODS`; `auth_sessions.revoked_at` | Restore the correct DB path, TTL or method list. Revocation is lazy (`helpers/auth_middleware.py :: _load_session`): sessions that made a request while their method was off are ended for good, but those that sent none meanwhile work again once it is switched back on (within their 24 hours). |
| **A user is logged out a few minutes after changing their Qiita password** | Expected: the re-check every 5 minutes of a classic session finds the account's password hash changed and revokes every session of that account, qiita-miint ones included | — | Log in again (either way). |
| **qiita-miint sign-in answers 409** "This email's QiitaExplore account belongs to a different Qiita-Miint account." | Expected: the email's account already has a different qiita-miint principal recorded — the address moved between qiita-miint accounts | Logs for `qiita-miint principal … refused` (both ids) | Sign in with classic Qiita for that email. There is no tool to re-point the account to the new principal; changing `users.principal_idx` by hand hands that account's data to the new holder. |
| **qiita-miint sign-in answers 503** | "Qiita-Miint is unreachable": `whoami` timed out (3 s), failed, or the per-worker breaker is open after 3 such failures (closes after 30 s). "The server is busy": this worker was already mid-`whoami` for 0.5 s | Logs for `whoami transient failure`, `whoami upstream 5xx`, `whoami unexpected status` | Check `QIITA_CONTROL_PLANE_URL` reachability from barnacle. A burst of connects (a flood) produces the busy answer — see the Cloudflare rule in [`../DEPLOYING.md`](../DEPLOYING.md). |
| **Search times out or returns very few results** | Per-probe `statement_timeout` (`SAMPLE_SEARCH_PROBE_TIMEOUT_MS`, default 15 s) killing sample probes, or the candidate set being too narrow | Logs for `[search_studies] text_hits=` / `sample_hits=` and `probe study=... failed` | Compare `text_hits` against `sample_hits` to see which half is starving. Raise `SAMPLE_SEARCH_PROBE_TIMEOUT_MS` or `SAMPLE_SEARCH_DEFAULT_CANDIDATES` — both cost PostgreSQL load. Sample search returns partial results rather than failing, so "too few" is the expected shape of this failure. |
| **Stale study data after a Qiita-side change** | Layered caching: a per-worker 1-hour header memo plus a 6-hour SQLite `study_detail_cache` | `study_detail_cache` rows; [`03-data-access-and-caching.md`](03-data-access-and-caching.md) | Restart gunicorn to clear the in-process memo. The SQLite layer needs its rows deleted — its 6-hour TTL is hardcoded, not tunable, and a partial refresh resets the clock for the whole row. Expect inconsistency between workers until both layers turn over. |
| **Merge job stuck in `running` forever** | The accepting worker restarted or was killed; the job lived only in that worker's `_bg_executor` | `merge_jobs` rows with `status='running'` and an old `updated_at`; absence of `[merge:<job_id>]` lines after a point | No automatic recovery exists. Update the row to `failed` manually and resubmit. Nothing reaps these — see [Routine maintenance](#routine-maintenance). |
| **Merge job fails immediately** on barnacle | The merge executor is dev-only. It shells out to `conda run -n <MERGE_CONDA_ENV>` on the **local** host and reads BIOM files from local paths (TKT-015) | `backend/helpers/merge_executor.py` module docstring; logs for `[merge:<job_id>]` stderr lines | Not a configuration problem — the code path assumes a local conda env and local artifact files. The module's own TODO is to replace it with an SFTP+SSH pipeline. Verify `MERGE_CONDA_ENV` exists locally as a first check, then treat it as known-unfinished. |
| **Boot fails on a fresh checkout** | Usually `QIITA_CONFIG_FP` — hardcoded to one machine's absolute path, and not overridable from the environment | A `FileNotFoundError` traceback naming `qiita_core/configuration_manager.py` as the workers import the app (an *unset* variable gives no error at all: it silently falls back to the test config, TKT-113) | Edit `start_barnacle.sh` to point at this host's config file. Also confirm the `qiita-web` conda env exists — see [`../INSTALL.md`](../INSTALL.md). |
| **PostgreSQL connection exhaustion** (`FATAL: sorry, too many clients`) | Per-worker pools multiply; sample search adds a fresh pool per call | `PG_POOL_MAX_CONN`; server-side `pg_stat_activity` | Do the arithmetic in [Capacity](#capacity) before changing anything. Lowering `PG_POOL_MAX_CONN` or the worker count both help; lowering `SAMPLE_SEARCH_*` candidate counts reduces the spiky component. |
| **`database is locked` from SQLite** | Many writers on one file, and a writer that waited past the 30-second busy timeout (`_BUSY_TIMEOUT_MS`) | `backend/store/db.py :: _conn` | See the hazard note in [Capacity](#capacity). Reducing worker count reduces contention. |
| **Frontend 404s while the API works** | `nginx.conf`'s `location /` still has the literal `root /path/to/qiita_explore/frontend;` | `nginx.conf` | Set `root` to this deployment's absolute frontend path. |
| **Login succeeds, then the next request is 401** — the session cookie never comes back | Cookie rejected by the browser. The session cookie is `__Host-qe_sid` (`qe_sid` when `QIITA_EXPLORE_COOKIE_SECURE` is false), `HttpOnly`, `SameSite=Lax`, `Secure` per that variable (default `true`), `path=/`, no `Domain` | `backend/routes/auth_routes.py :: _cookie_kwargs`; the browser's cookie inspector | A `Secure` (and every `__Host-`) cookie over plain HTTP is dropped on any origin the browser does not treat as trustworthy. `localhost` and `127.0.0.1` are exempt, which is why the dev topology works — a plain-HTTP deployment on a real hostname is not. Serve over TLS, or set the variable `false` for that deployment only. |
| **Cross-origin requests fail in dev** | The page's origin is missing from `QIITA_EXPLORE_ALLOWED_ORIGINS` | `backend/run.py` (Flask-CORS); `backend/routes/auth_routes.py :: _origin_error` | Empty is correct behind a same-origin proxy. In a split dev setup, list the page's exact origin; it serves both CORS and the login `Origin` check. |

---

## Capacity

Do this arithmetic before raising the worker count. Every figure below is a direct consequence of gunicorn forking four processes that share nothing in Python memory ([`01-architecture.md`](01-architecture.md)).

Let **W** = workers (`-w`, currently 4) and **T** = threads per worker (`--threads`, currently 2).

### Concurrent requests

```
concurrent requests = W × T = 4 × 2 = 8
```

This is a hard ceiling on requests *in flight*, and chat is the reason it binds: an SSE stream occupies its thread for the entire turn, not for a few milliseconds. Eight users mid-conversation saturate the deployment; the ninth request queues.

### PostgreSQL connections

Two components, one steady and one spiky.

```
steady   = W × (PG_POOL_MAX_CONN + 4)          = 4 × (8 + 4)      = 48
spiky    = (concurrent sample searches) × probe_pool_size,  probe_pool_size ≤ 16
worst    = W × (PG_POOL_MAX_CONN + 4 + T × 16) = 4 × (8 + 4 + 32) = 176
```

The steady term is two pools per worker, each built lazily on first use: the shared `ThreadedConnectionPool(1, 8)` (`helpers/pg_pool.py`), and the login pool, `ThreadedConnectionPool(1, 4)` (`helpers/qiita_accounts.py`), which serves classic login and the classic-session re-check. **`PG_POOL_MAX_CONN=8` is a per-worker setting** — the deployment's real ceiling is 48 (32 shared + 16 login), not 8.

The spiky term is `sample_search`, which opens a **fresh pool per call** (it needs its own `statement_timeout`, which cannot be attached to a borrowed shared connection) sized `min(len(candidate_ids), 16)`. Every concurrent sample search adds up to 16 more connections for its duration. The worst case above assumes every request thread is running one simultaneously — unlikely, but it is the number PostgreSQL's `max_connections` has to survive.

Deep search (`SAMPLE_SEARCH_DEEP_CANDIDATES=500` versus `40`) does not raise the connection ceiling — the pool is still capped at 16 — but it lengthens how long those connections are held, which makes concurrent spikes overlap more.

### Threads

```
per worker (worst)  = T request threads + T × 16 probe threads + 4 _bg_executor = 2 + 32 + 4 = 38
deployment          = W × 38 = 152
```

`_bg_executor` is `ThreadPoolExecutor(max_workers=4)` **per worker**, so 16 background slots total. Work submitted by a request is visible only to the worker that accepted it — which is why a merge cannot be picked up by another worker after a restart.

### SQLite

One file, `synchronous=NORMAL`. The journal mode depends on where the file lives (`backend/store/db.py :: _JOURNAL_MODE`). Under `/ddn_scratch/` — where `start_barnacle.sh` puts both the deployment and the dev database — it is **DELETE**, because WAL's locking and shared memory fail on that network filesystem; anywhere else (the `backend/data` default) it is WAL. In DELETE mode a commit has to wait for readers to finish and holds off new ones meanwhile, so the four processes' readers and writers all contend for one file lock. And the writer count is:

```
potential writers = W × (T + 4) = 4 × 6 = 24
```

> **Hazard.** `backend/store/db.py :: _conn` opens every connection with `timeout=30` and `PRAGMA busy_timeout = 30000` (`_BUSY_TIMEOUT_MS`). Under contention, a writer that cannot acquire the lock within 30 seconds raises `sqlite3.OperationalError: database is locked` — surfacing as a 500 on whatever request happened to be writing, after that request has held its thread for the wait. Nothing in the current worker count makes this likely, but it scales badly: doubling `-w` doubles the writer population against an unchanged lock.

### Worked example — doubling to 8 workers

Substituting **W = 8** into the formulas above, before touching anything else:

| Quantity | At W=4 | At W=8 |
|---|---|---|
| Concurrent requests | 8 | 16 |
| Steady PG connections | 48 | 96 |
| Worst-case PG connections | 176 | 352 |
| `_bg_executor` slots | 16 | 32 |
| Potential SQLite writers | 24 | 48 |
| Independent header-memo copies | 4 | 8 |

The steady figure is the one to check against PostgreSQL's `max_connections`, which is shared with every other client of that database — including classic Qiita itself. The worst-case figure is what a burst of concurrent sample searches can produce, and it is the number that causes `FATAL: sorry, too many clients` when it is not budgeted for. If 96 steady connections is not available, lower `PG_POOL_MAX_CONN` in the same change: at W=8, `PG_POOL_MAX_CONN=2` restores the original steady ceiling of 48 (the login pool's 4 per worker is fixed in code).

Doubling the memo copies is the quieter cost. A study header cached on one worker is cold on the other seven, so the effective miss rate on that layer rises with W, and PostgreSQL sees more header reads even at unchanged user load.

### The rule of thumb

Raising `-w` multiplies, simultaneously: PostgreSQL connections, background thread slots, SQLite writers, and the number of independent copies of the study-header memo (which raises the cache miss rate proportionally — a header cached on one worker is cold on the others). It is not a free knob. If the bottleneck is concurrent *streams*, raising `--threads` is cheaper: it adds request capacity without adding another PG pool or another cache copy, at the cost of more threads contending inside one GIL.

---

## Routine maintenance

Nothing on this list is automated. All four items grow without bound.

**Session rows are purged only on login.** `backend/store/auth_store.py :: purge_expired_sessions` hard-deletes rows past absolute expiry and revoked rows older than 7 days. It runs on every successful login or connect (since 2026-10-12, TKT-056) and nowhere else, so a quiet deployment keeps its rows until someone signs in. This is a storage-growth issue and not a security one: `get_session_by_token` rejects expired sessions regardless of whether their rows are still present. The login limiter's file prunes itself on write.

**Merge result tarballs are never cleaned up.** Verified in `backend/helpers/merge_executor.py :: run_merge_job`: the temporary job directory is `shutil.rmtree`'d in a `finally` block, but the final `{job_id}.tar.gz` is moved into `MERGE_RESULTS_DIR` and left there permanently. No route deletes it, no TTL applies, and deleting a merge job or its workspace does not remove the file. These are full merged BIOM bundles, so the directory grows in proportion to total merges ever run, not to merges currently useful. It needs periodic pruning against the `merge_jobs` table.

**Log rotation is external.** The app writes to stderr and configures no rotation. Under systemd, journald's own retention policy applies to that stream. If the backend is launched by hand with stderr redirected to a file, that file grows without limit — `logrotate` or an equivalent is the operator's responsibility. The one file handler the app does configure, `agent_turns.log` ([above](#what-is-emitted-and-where-it-lands)), is never rotated either: it grows by a few hundred bytes per chat turn, all four workers append to it, and the module leaves rotation to the operator (`helpers/turn_log.py`).

**SQLite growth.** Beyond sessions, three tables grow monotonically with use: `study_detail_cache` (rows are refreshed but never evicted — the TTL governs whether a row is *trusted*, not whether it is *kept*), `biom_sample_cache` (permanent by design, since Qiita artifacts are immutable and their sample IDs cannot change), and chat message history (`project_chat_messages`, `global_chat_messages`, including a `ui_payload` blob per agentic turn). On `/ddn_scratch` the database uses a DELETE journal ([Capacity](#sqlite)), so there is no `-wal` file to watch; the main file only grows unless `VACUUM` is run.

**Orphaned merge jobs.** Related to the above and worth a periodic query: rows in `merge_jobs` with `status='running'` and an `updated_at` older than the merge subprocess timeout (600 s) plus a margin are almost certainly orphaned by a worker restart and will never change state on their own. A job's states are `pending`, then `running`, then `done` or `failed`. `pending` is written when the row is created (`backend/store/merge_crud.py :: create_merge_job`, at submission); the other three go through the single `_on_status` callback in `backend/routes/merge_routes.py :: submit_merge_job`. Nothing else transitions them.

**`.env` backups accumulate, and they hold secrets.** `Qiita/barnacle_backend_env.sh` runs `cp "${ENV_FILE}" "${ENV_FILE}.bak.$(date +%Y%m%d%H%M%S)"` on **every** invocation, and never prunes. Each backup is a full copy of the backend's `.env`, which on a correctly configured host contains the LLM API keys in plaintext (and, in backups from before 2026-10-12, the old PAT-encryption key, which no longer protects anything). The script's job — pinning control-plane variables — matters again now that the qiita-miint login is back, so stop its full-file backups before running it again (or edit `.env` by hand); the backups already on the host still need pruning, and keep the directory's permissions in mind when you do.
>
> Tracked as **TKT-045**.

**None of this is scheduled.** There is no cron entry, no APScheduler, and no startup hook in the repo that performs any of the above. If these tasks are running on a host, they were added out-of-band and are not described by anything checked in.

---

*See also: [`01-architecture.md`](01-architecture.md) for the process model these numbers derive from · [`appendix-d-configuration.md`](appendix-d-configuration.md) for every variable and its default · [`02-authentication.md`](02-authentication.md) for login and session failure semantics · [`../INSTALL.md`](../INSTALL.md) for first-time setup.*
