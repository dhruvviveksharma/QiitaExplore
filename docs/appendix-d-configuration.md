# Appendix D — Configuration

*Every environment variable, tunable constant, and system prompt that changes QiitaExplore's behavior, with its real default and where it is read.*

---

## Read this first: configuration comes from a `.env` **file**, not the shell

`backend/config.py` calls `load_dotenv()` at module import, before any variable is read. python-dotenv resolves the file by walking up from the directory containing `config.py` — so the file it finds is **`qiita_explore/.env`**.

This matters more than it looks. The backend runs under gunicorn as a service (`qiita_explore/start_barnacle.sh`), and a service inherits essentially nothing from the shell you were sitting in when you configured something. Exporting a variable in your terminal, or putting it in `~/.bashrc`, has no effect on the running backend. Two consequences:

- **To change a setting, edit `qiita_explore/.env` and restart gunicorn.** One wrinkle, documented below: an Anthropic key stored in the SQLite `meta` table overrides `ANTHROPIC_API_KEY`.
- **The only variables that legitimately live in the shell are the ones the start scripts export themselves** — `QIITA_CONFIG_FP`, `QIITA_EXPERIMENT_DB_PATH` and `MERGE_RESULTS_DIR` in `start_barnacle.sh` (and again in `run_agent_harness.sh`), plus `AGENT_DEBUG` / `HARNESS_LOG_FP` in `run_agent_harness.sh`. Everything else belongs in the `.env` file. (A shell export of a `.env` name still wins, because `load_dotenv()` does not override variables already present in the environment — but relying on that is how configuration drift starts.)

Because `config.py` reads every variable at import time, **the restart column below is "yes" for every variable**. There is no reload endpoint and no file watcher.

---

## Environment variables

Each variable is anchored for cross-referencing: `#env-<NAME>`.

### LLM / provider

<a id="env-OPENAI_API_KEY"></a>
<a id="env-API_KEY"></a>
<a id="env-ANTHROPIC_API_KEY"></a>

| Name | Default | Consumed by | Effect | Restart? |
|---|---|---|---|---|
| `OPENAI_API_KEY` | *(none)* | `backend/config.py` (module level) | API key for the NRP-Nautilus OpenAI-compatible endpoint (`https://ellm.nrp-nautilus.io/v1`). Checked first. | Yes |
| `API_KEY` | *(none)* | `backend/config.py` (module level) | Fallback for the same NRP key — `API_KEY` is used only if `OPENAI_API_KEY` is unset. The local `.env` uses this name. | Yes |
| `ANTHROPIC_API_KEY` | `""` | `backend/config.py` (module level, and `backend/config.py :: get_client`), `backend/routes/study_routes.py :: api_get_settings` | API key for the three `claude-*` models, shared by every user. Unset (and no key in `meta`): the model picker shows the Claude models disabled, "not configured on this server". A key stored in `meta` wins over this — see below. | Yes |

**The stored-key override.** `backend/config.py :: get_client` returns `(client, provider)`. For a model whose metadata says `provider: "anthropic"`, it does *not* reuse the import-time client. It re-reads the key on every call:

```python
if provider == "anthropic":
    from store.crud import get_setting
    key = get_setting('anthropic_api_key') or ANTHROPIC_API_KEY
    return _anthropic.Anthropic(api_key=key, timeout=300.0), "anthropic"
```

`get_setting` reads the SQLite `meta` table (`backend/store/crud.py :: get_setting`). Until 2026-10-12, `POST /api/settings` let any signed-in user write that row from the model picker — and so replace the key every user's Claude requests were billed to (TKT-042). That route is removed; nothing writes `meta.anthropic_api_key` any more. But a key written before then is **still read first**: on such a database, changing `ANTHROPIC_API_KEY` has no effect until the `meta` row is deleted. Every variable on this page is bound to a module-level name at import and requires a process restart.

Both provider clients are constructed with a **300-second timeout**, hardcoded in `backend/config.py`.

### Authentication

<a id="env-AUTH_SESSION_ABSOLUTE_TTL_SECONDS"></a>
<a id="env-QIITA_EXPLORE_COOKIE_SECURE"></a>
<a id="env-QIITA_EXPLORE_PUBLIC_ORIGIN"></a>
<a id="env-QIITA_EXPLORE_ALLOWED_ORIGINS"></a>
<a id="env-QIITA_EXPLORE_CLIENT_IP_HEADER"></a>
<a id="env-QIITA_EXPLORE_LOGIN_KEY"></a>
<a id="env-QIITA_EXPLORE_LIMITER_DB"></a>
<a id="env-QIITA_EXPLORE_LOGIN_METHODS"></a>

Both logins — classic-Qiita email + password, and a qiita-miint `qk_` token — reaching one account per email ([`02-authentication.md`](02-authentication.md)). The qiita-miint login's own addresses are under [Qiita connectivity](#qiita-connectivity).

| Name | Default | Consumed by | Effect | Restart? |
|---|---|---|---|---|
| `QIITA_EXPLORE_LOGIN_METHODS` | `classic,miint` | `backend/config.py` (`LOGIN_METHODS`), `backend/routes/auth_routes.py` | Comma-separated login methods to enable: `classic` (`POST /api/auth/login`), `miint` (`POST /api/auth/connect`, `GET /api/auth/login-url`). A disabled method's routes answer **404**, and its existing sessions are revoked on their next request; `GET /api/auth/me` returns the list as `login_methods`, and the login page shows only those cards. Empty, or anything other than those two names, raises `ValueError` at import — the backend won't start without a usable login. With `miint` on, `QIITA_CONTROL_PLANE_URL` becomes required (below). | Yes |
| `AUTH_SESSION_ABSOLUTE_TTL_SECONDS` | `86400` (computed as `24 * 3600`) | `backend/store/auth_store.py`, `backend/routes/auth_routes.py` | Hard session lifetime, for both logins; also the session cookie's `max_age`. There is deliberately no idle timeout. Separately, a classic-Qiita session is re-checked against classic Qiita every 5 minutes (a constant, below); a qiita-miint session is not, so this is its only expiry. | Yes |
| `QIITA_EXPLORE_COOKIE_SECURE` | `true` | `backend/config.py`, `backend/routes/auth_routes.py :: _cookie_kwargs` | `Secure` flag on the session and known-device cookies. Anything in `false` / `0` / `no` (case-insensitive) disables it. On, the cookies are named `__Host-qe_sid` / `__Host-qe_dev` (host-only, `path=/`); off, `qe_sid` / `qe_dev` — for plain-HTTP loopback dev only. | Yes |
| `QIITA_EXPLORE_PUBLIC_ORIGIN` | `""` | `backend/routes/auth_routes.py :: _origin_error` | The exact origin (`scheme://host[:port]`, trailing `/` stripped) browsers load QiitaExplore from in production, e.g. `https://qiita-explore.knight-lab-dev.org`. `POST /api/auth/login` and `POST /api/auth/connect` require their `Origin` header to equal this or an entry of `QIITA_EXPLORE_ALLOWED_ORIGINS`; with neither set, both answer **503** "Login is not configured on this server." | Yes |
| `QIITA_EXPLORE_ALLOWED_ORIGINS` | `""` → empty list | `backend/run.py` (Flask-CORS), `backend/routes/auth_routes.py` | Comma-separated **exact** origins allowed to make credentialed cross-origin requests, and accepted as login and connect `Origin`s — for dev, where the page and the API are on different ports. Each entry must be a literal origin (`https?://host[:port]`); anything else raises `ValueError` at import, because Flask-CORS would treat regex characters as a pattern. Empty means no CORS, which is correct for a same-origin deployment. | Yes |
| `QIITA_EXPLORE_CLIENT_IP_HEADER` | `""` → no per-client limit | `backend/routes/auth_routes.py :: _client_ip` | The request header carrying the real client IP — its **last** comma-separated entry, the one the trusted proxy wrote, parsed as an IP — used for the per-client login block (30 failed attempts / 15 min → 15-min block). Set it **only** once the proxy chain guarantees the header can't be forged — see traps. | Yes |
| `QIITA_EXPLORE_LOGIN_KEY` | *computed* — `<tempfile.gettempdir()>/qiita_explore-<uid>/login_key.pem` | `backend/config.py` (`LOGIN_KEY_PATH`), `backend/helpers/login_crypto.py` | The RSA-3072 private key sign-in secrets are sealed to in the browser. Created on first use (by `start_barnacle.sh` before the workers start), mode `0600`, in a folder that must be owned by the backend's user and not group- or world-writable. Unusable → sign-in answers 503. Keep it on a persistent local path: a cleaned-out temp file is just replaced, but every open sign-in page then retries once. Rotate by deleting it and restarting. | Yes |
| `QIITA_EXPLORE_LIMITER_DB` | *computed* — `<tempfile.gettempdir()>/qiita_explore-<uid>/login_limiter.db` | `backend/config.py`, `backend/helpers/login_limiter.py` | The login limiter's own SQLite file: attempt counters, known devices, and the record of used sign-in challenges (`used_challenges`). Put it on local disk, not `/ddn_scratch`. The file and its folder must be owned by the backend's user and not group- or world-writable (the folder is created `0700`, the file set `0600`). If it can't be used, sealed sign-in fails before any password or token is checked — the challenge is recorded while the browser's envelope is opened — so **both** logins answer 503 "Sign-in is unavailable right now — try again shortly." (`backend/routes/auth_routes.py :: _open_sealed`). | Yes |

The cookie names are not configurable; they are `SESSION_COOKIE_NAME` / `DEVICE_COOKIE_NAME` in `backend/config.py`, derived from `QIITA_EXPLORE_COOKIE_SECURE`.

### Qiita connectivity

<a id="env-QIITA_CLASSIC_URL"></a>
<a id="env-QIITA_CONTROL_PLANE_URL"></a>
<a id="env-QIITA_CONTROL_PLANE_ALLOW_HTTP"></a>
<a id="env-QIITA_PUBLIC_LOGIN_URL"></a>
<a id="env-QIITA_LOGINROCKET_URL"></a>
<a id="env-QIITA_WHOAMI_TIMEOUT_SECONDS"></a>
<a id="env-QIITA_CONFIG_FP"></a>
<a id="env-QIITA_BASE_DATA_DIR"></a>

| Name | Default | Consumed by | Effect | Restart? |
|---|---|---|---|---|
| `QIITA_CLASSIC_URL` | `https://qiita.ucsd.edu` | `backend/routes/auth_routes.py :: api_auth_me` | Classic Qiita's web address, returned as `qiita_url` by `GET /api/auth/me`. The classic sign-in card links "Forgot password?" (`/auth/forgot/`) and "Create a Qiita account" (`/auth/create/`) to it. Trailing slash stripped. Display only — the backend never calls it. | Yes |
| `QIITA_CONTROL_PLANE_URL` | *(none — required when `miint` is in `QIITA_EXPLORE_LOGIN_METHODS`)* | `backend/config.py`, `backend/helpers/qiita_client.py :: whoami` | Base URL of the qiita-miint control plane for **backend-to-qiita-miint** calls — only `GET /api/v1/auth/whoami`, once per connect. Whitespace and trailing slash stripped. With the qiita-miint login on, unset raises `ValueError` at import, and so does anything not starting with `https://` unless `QIITA_CONTROL_PLANE_ALLOW_HTTP` is on. Whatever answers here can open **any** account, classic ones included, because email is the link — see traps. Unreachable → every connect answers **503**. | Yes |
| `QIITA_CONTROL_PLANE_ALLOW_HTTP` | unset (off) | `backend/config.py` | `1` / `true` / `yes` (case-insensitive) lets `QIITA_CONTROL_PLANE_URL` be plain `http://`. Only for a channel no other local user can take over — see traps. | Yes |
| `QIITA_PUBLIC_LOGIN_URL` | *computed* — falls back to `QIITA_CONTROL_PLANE_URL` (no https check of its own) | `backend/routes/auth_routes.py :: api_auth_login_url` | Base URL the user's **browser** is sent to for the qiita-miint login (`<this>/api/v1/auth/login`). Separate from the above because in a split-tunnel deployment (the backend reaches the control plane over a tunnel, the browser reaches it directly) the two addresses differ. Trailing slash stripped. | Yes |
| `QIITA_LOGINROCKET_URL` | `""` → disabled | `backend/routes/auth_routes.py :: api_auth_login_url` | AuthRocket LoginRocket realm base (e.g. `https://<realm>.e2.loginrocket.com`). When set, `/api/auth/login-url` wraps the control-plane login in `<this>/logout?redirect_uri=<url-encoded login URL>`, so a cached AuthRocket session can't complete the login as the previously signed-in user. **Leave unset** — see traps. | Yes |
| `QIITA_WHOAMI_TIMEOUT_SECONDS` | `3` (parsed as float) | `backend/helpers/qiita_client.py :: whoami` | httpx timeout for the connect-time `whoami` call. A timeout counts as transient (toward the circuit breaker) and surfaces as connect **503**; the request thread is held that long. | Yes |
| `QIITA_CONFIG_FP` | *(none)* → `qiita_core/support_files/config_test.cfg` | vendored `qiita_core/configuration_manager.py` | Path to the Qiita config file supplying **PostgreSQL credentials** (user, password, database, host, port) — for study data and, through `helpers/qiita_accounts.py`'s own pool, for login. Read via `environ["QIITA_CONFIG_FP"]`; when it is unset the `KeyError` is caught and the manager silently loads its bundled test config instead (`localhost`, database `qiita_test`) — no error, just the wrong database (TKT-113). Not read by `config.py`; both start scripts always export it. | Yes |
| `QIITA_BASE_DATA_DIR` | `""` | `backend/helpers/qiita_fetch.py`, `backend/helpers/artifact_graph.py` (and `fastq_manifest.py` through it), `backend/helpers/biom_samples.py`, `backend/helpers/merge_executor.py` | Prefix prepended to **relative** artifact filepaths from the Qiita DB. Empty means paths are used as-is — fine when the DB stores absolute paths, broken when it does not. The FASTQ manifest and file-list exports (`fastq_manifest.py`) refuse to run without it. | Yes |

`QIITA_CONFIG_FP` is the one variable that is hardcoded to an absolute path in checked-in scripts (`/home/d4sharma/qiita-web/qiita_config.cfg` in both `start_barnacle.sh` and `run_agent_harness.sh`). It is machine-specific and will not resolve on another host.

### Storage & pooling

<a id="env-QIITA_EXPERIMENT_DB_PATH"></a>
<a id="env-PG_POOL_MIN_CONN"></a>
<a id="env-PG_POOL_MAX_CONN"></a>

| Name | Default | Consumed by | Effect | Restart? |
|---|---|---|---|---|
| `QIITA_EXPERIMENT_DB_PATH` | *computed* — `backend/data/projects.db` | `backend/store/db.py` | Path to the local SQLite store (projects, chats, messages, sessions, caches). `start_barnacle.sh` sources `detect_env.sh`, which resolves the current git branch to `deployment` (master) or `dev` (anything else) and sets `QE_DATA_ROOT` to `/ddn_scratch/d4sharma/QiitaExploreDB/{deployment\|dev}`; `start_barnacle.sh` then `mkdir -p`s it and exports `$QE_DATA_ROOT/projects.db`, keeping a value already set. | Yes |
| `PG_POOL_MIN_CONN` | `1` | `backend/helpers/pg_pool.py` | Minimum connections in the read-only PostgreSQL pool: the ones kept open while idle. | Yes |
| `PG_POOL_MAX_CONN` | `8` | `backend/helpers/pg_pool.py` | Maximum connections in that pool. This is a per-gunicorn-worker pool; multiply by the worker count for real database load. | Yes |

The `backend/data/` default directory is created at import time by `backend/store/db.py`, so the fallback path always exists even when the variable points elsewhere.

### Search tuning

<a id="env-GLOBAL_SEARCH_SQL_LIMIT_BROAD"></a>
<a id="env-GLOBAL_SEARCH_SQL_LIMIT_NARROW"></a>
<a id="env-SAMPLE_SEARCH_DEFAULT_CANDIDATES"></a>
<a id="env-SAMPLE_SEARCH_DEEP_CANDIDATES"></a>
<a id="env-SAMPLE_SEARCH_PROBE_TIMEOUT_MS"></a>

| Name | Default | Consumed by | Effect | Restart? |
|---|---|---|---|---|
| `GLOBAL_SEARCH_SQL_LIMIT_BROAD` | `120` | `backend/routes/study_routes.py`, `backend/services/llm.py` | Row limit for broad text searches, and the Browse grid's row cap for a filters-only search (facets, no keywords). Either way it reaches `services/study_service.py :: search_studies_with_sql`, which clamps the limit to `1…150`. | Yes |
| `GLOBAL_SEARCH_SQL_LIMIT_NARROW` | `50` | `backend/services/llm.py` | Row limit for narrow/targeted searches. Same `1…150` clamp. | Yes |
| `SAMPLE_SEARCH_DEFAULT_CANDIDATES` | `40` | `backend/helpers/agent_tools.py` | How many studies the per-sample metadata probe fans out across in normal mode. | Yes |
| `SAMPLE_SEARCH_DEEP_CANDIDATES` | `500` | `backend/helpers/agent_tools.py`, `backend/routes/study_routes.py` | Same, in deep-search mode. Selected by the `deep_search` flag. | Yes |
| `SAMPLE_SEARCH_PROBE_TIMEOUT_MS` | `15000` | `backend/helpers/sample_search.py` | Per-connection PostgreSQL `statement_timeout`, passed as `options=f"-c statement_timeout={…}"` on the probe pool. A probe that exceeds it is killed by the server, not the client. | Yes |

Sample search is bounded on three independent axes, and all three must be understood together: candidate count (above), keywords per probe (`_MAX_KEYWORDS_PER_PROBE`, non-env), and statement timeout (above). See the non-env table.

### Context budgeting

<a id="env-PINNED_CHARS_PER_STUDY"></a>
<a id="env-PINNED_INLINE_STUDIES"></a>

| Name | Default | Consumed by | Effect | Restart? |
|---|---|---|---|---|
| `PINNED_CHARS_PER_STUDY` | `60000` | `backend/helpers/pinned_context.py`, `backend/helpers/agent_tools.py` | Characters each inlined pinned study may spend, clamped by `int(context_budget_chars(model) * 0.65) // n_inline` so the constant can't overflow a small context window. Also the size of the text block `get_study_report` / `get_project_study_report` return to the model, which is not clamped. | Yes |
| `PINNED_INLINE_STUDIES` | `5` | `backend/helpers/pinned_context.py` | How many pinned studies are inlined in full. The rest become one-line manifest entries naming `get_study_report(<id>)` — but only when the caller actually has tools; without them every pinned study is inlined and the budget is split across all of them. | Yes |

**When the clamp fires.** Both chat streams build pinned context with tools, so at most 5 studies are inlined. There the clamp never fires on today's roster: the smallest budget, the Claude models' 672,000 chars, gives 436,800 / 5 = 87,360 per study. The `/pin` acknowledgement is different. It streams without tools (`helpers/pin_flow.py :: stream_pin_flow`), so every pinned study is inlined, up to the 10-pin cap. There the clamp fires at **8 or more pins** on the ~200k-token models — the three Claude models and `minimax-m2`. With 8 pins, a Claude model gets 54,600 chars per study and `minimax-m2` gets 55,965; with 10, 43,680 and 44,772. On `glm-5`, `qwen3-small` and `deepseek-v4-flash` it never fires.

Note that the overall LLM context budget is **not** an environment variable. `backend/config.py :: context_budget_chars` derives it from the selected model's context window — see the model roster.

### Agent loop and history

<a id="env-SEARCH_CALLS_PER_MESSAGE"></a>
<a id="env-LLM_RETRY_MAX"></a>
<a id="env-LLM_RETRY_BASE_DELAY_MS"></a>
<a id="env-HISTORY_KEEP_VERBATIM_TOKENS"></a>
<a id="env-HISTORY_COMPACTION_RESERVE_TOKENS"></a>
<a id="env-TRANSCRIPT_TOOL_RESULT_CHARS"></a>

| Name | Default | Consumed by | Effect | Restart? |
|---|---|---|---|---|
| `SEARCH_CALLS_PER_MESSAGE` | `5` | `backend/helpers/agent.py` | Executed `search_studies` / `search_project_studies` calls the model may make per user message; empty-input and crashed calls don't count. Past it, both tools are removed from the schema for the rest of the turn. `search_by_sample` is not counted (TKT-112). | Yes |
| `LLM_RETRY_MAX` | `3` | `backend/helpers/llm_retry.py` | Attempts per LLM call on a transient error (429, 5xx, connection) — so `3` means at most two retries. There is no retry once the attempt has streamed output. | Yes |
| `LLM_RETRY_BASE_DELAY_MS` | `2000` | `backend/helpers/llm_retry.py` | The first backoff, doubled for each later one: at the defaults, 2 s, then 4 s. | Yes |
| `HISTORY_KEEP_VERBATIM_TOKENS` | `20000` | `backend/helpers/chat_history.py`, `backend/helpers/context_fit.py` | When replayed history has to be compacted, the newest whole turns that fit in this many tokens (at 3.5 chars per token) stay verbatim; older turns are summarized by the same model. The overflow retry in `context_fit.py` keeps a quarter of it. | Yes |
| `HISTORY_COMPACTION_RESERVE_TOKENS` | `16384` | `backend/helpers/chat_history.py`, `backend/helpers/context_usage.py` | Headroom kept for the turn's own growth. History is compacted once it exceeds the model's context budget minus the system prompt, the study context and this reserve; the composer's context bar marks the same point (`compact_at`). | Yes |
| `TRANSCRIPT_TOOL_RESULT_CHARS` | `2000` | `backend/helpers/chat_transcript.py`, `backend/helpers/context_fit.py` | Per-tool-result cap in the `model_transcript` saved with each agent turn, which later turns replay; the live turn still sees full results. The overflow retry trims tool results to the same length. | Yes |

### Merge

<a id="env-MERGE_CONDA_ENV"></a>
<a id="env-MERGE_RESULTS_DIR"></a>

| Name | Default | Consumed by | Effect | Restart? |
|---|---|---|---|---|
| `MERGE_CONDA_ENV` | `qiita` | `backend/helpers/merge_executor.py` | Conda environment name passed to `conda run -n <env>` for the merge subprocess. | Yes |
| `MERGE_RESULTS_DIR` | *computed* — `backend/data/merge_results` | `backend/helpers/merge_executor.py` | Where merge job working directories and the final `{job_id}.tar.gz` land. `start_barnacle.sh` overrides this the same way as `QIITA_EXPERIMENT_DB_PATH` — `/ddn_scratch/d4sharma/QiitaExploreDB/{deployment\|dev}/merge_results`. Created with `os.makedirs(..., exist_ok=True)` at import. | Yes |

The merge executor is explicitly dev-only. Its module docstring carries a `TODO (before merging to master)` to replace the local `subprocess` path with an SFTP+SSH pipeline. Both variables above configure a code path that will not work on a remote deployment regardless of their values.

### Debug / dev / harness

<a id="env-AGENT_TURN_LOG_FP"></a>
<a id="env-AGENT_DEBUG"></a>
<a id="env-HARNESS_LOG_FP"></a>
<a id="env-HARNESS_TEXT_PREVIEW"></a>
<a id="env-BARNACLE_URL"></a>
<a id="env-QIITA_TEST_MODEL"></a>
<a id="env-E2E_RUN_ID"></a>

| Name | Default | Consumed by | Effect | Restart? |
|---|---|---|---|---|
| `AGENT_TURN_LOG_FP` | *computed* — `agent_turns.log` beside the SQLite store | `backend/helpers/turn_log.py` | The per-turn lifecycle log: one pipe-delimited line per event (`turn_start`, `tool_fail`, `max_rounds_exhausted`, `synthesis_empty`, `turn_done`, …), greppable by chat id. Append-only and never rotated; an unwritable path disables it with one warning and never breaks a turn. | Yes |
| `AGENT_DEBUG` | unset | `backend/agent_harness.py` | Any truthy value sets the harness log level to `DEBUG` instead of `INFO`. Exported unconditionally by `run_agent_harness.sh`. Harness only — the gunicorn backend ignores it. | n/a (CLI) |
| `HARNESS_LOG_FP` | unset → `logs/harness_<timestamp>.log` | `backend/agent_harness.py` | File the harness tees ANSI-stripped stdout into. When unset the harness picks `logs/harness_<timestamp>.log` itself; `run_agent_harness.sh` sets the same shape. | n/a (CLI) |
| `HARNESS_TEXT_PREVIEW` | `2000` | `backend/agent_harness.py` | Characters of each tool result the harness prints. | n/a (CLI) |
| `BARNACLE_URL` | `http://localhost:5001` | `backend/tests/e2e/conftest.py` | Base URL the end-to-end test suite points at. Test-only. | n/a (tests) |
| `QIITA_TEST_MODEL` | unset (the backend's default model) | `backend/tests/e2e/parity_helpers.py` | Model the e2e chat tests send. `run_full_suite.sh --model <id>` exports it. | n/a (tests) |
| `E2E_RUN_ID` | `manual` | `backend/tests/e2e/conftest.py` | Labels everything an e2e run creates `E2E-<id>`, so teardown and the final sweep can find it. `run_full_suite.sh` exports a timestamp. | n/a (tests) |

`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, and `API_KEY` are additionally read directly from `os.environ` by `backend/tests/e2e/parity_helpers.py`, bypassing `config.py`. `QIITA_EXPERIMENT_DB_PATH` is *written* by the unit suite to redirect it at a temporary database — by the autouse `fresh_db` fixture in `backend/tests/conftest.py` for every test, and again by about a dozen test modules (`test_auth.py`, `test_stream_routes.py`, …). The e2e suite logs in with `QIITA_TEST_EMAIL` / `QIITA_TEST_PASSWORD`, sending `QIITA_TEST_ORIGIN` as the `Origin` (`backend/tests/e2e/auth_client.py`; see `backend/tests/README.md`). `QIITA_TEST_ALLOW_FAILED_LOGIN=1` enables the wrong-password e2e test — dev only, since failed attempts count toward the account's login delay.

**Removed on 2026-10-12**, and ignored if still present in a `.env`: `QIITA_DEFAULT_DATA_CLAIMANT_PRINCIPAL_IDX` (the removed legacy `"default"` claim), `QIITA_EXPLORE_DEBUG_ERRORS` (it only affected master's `/auth/connect` error text; today's connect returns fixed messages), and `QIITA_EXPLORE_PAT_ENCRYPTION_KEY`. Delete them from deployed `.env` files so nobody mistakes them for live settings. The qiita-miint variables above (`QIITA_CONTROL_PLANE_URL`, `QIITA_PUBLIC_LOGIN_URL`, `QIITA_LOGINROCKET_URL`, `QIITA_WHOAMI_TIMEOUT_SECONDS`) are **live** — keep them; `QIITA_CONTROL_PLANE_URL` is required while the qiita-miint login is on.

### Minimum viable `.env`

The smallest file that produces a backend which boots, queries, authenticates, and answers:

```
API_KEY=<nrp-nautilus-key>
QIITA_EXPLORE_PUBLIC_ORIGIN=https://<the origin browsers load QiitaExplore from>
QIITA_EXPLORE_LIMITER_DB=/local/disk/path/qiita_explore_login_limiter.db
QIITA_EXPLORE_LOGIN_KEY=/local/disk/path/qiita_explore_login_key.pem
QIITA_CONTROL_PLANE_URL=https://<qiita-miint control plane, as the backend reaches it>
QIITA_PUBLIC_LOGIN_URL=https://<qiita-miint, as the browser reaches it>
QIITA_BASE_DATA_DIR=/path/to/qiita/data
```

Plus `QIITA_CONFIG_FP`, `QIITA_EXPERIMENT_DB_PATH` and `MERGE_RESULTS_DIR` exported by `start_barnacle.sh`. Without `QIITA_EXPLORE_PUBLIC_ORIGIN` (or, in dev, `QIITA_EXPLORE_ALLOWED_ORIGINS`) nobody can log in. The two control-plane lines are for the qiita-miint login, which is on by default: without `QIITA_CONTROL_PLANE_URL` (an `https://` URL, or `http://` plus `QIITA_CONTROL_PLANE_ALLOW_HTTP=true`) the backend won't import. With `QIITA_EXPLORE_LOGIN_METHODS=classic` they can go. Everything else has a default that is at least defensible.

The `.env` at `qiita_explore/.env` is gitignored (never committed); each deployment maintains its own. A typical one sets `API_KEY`, `QIITA_EXPLORE_PUBLIC_ORIGIN` (production) or `QIITA_EXPLORE_ALLOWED_ORIGINS` (dev), `QIITA_EXPLORE_LIMITER_DB`, `QIITA_CONTROL_PLANE_URL` / `QIITA_PUBLIC_LOGIN_URL`, and the cookie override for its topology.

### Alphabetical index

| Variable | Group | Default |
|---|---|---|
| [`AGENT_DEBUG`](#env-AGENT_DEBUG) | Debug/harness | unset |
| [`AGENT_TURN_LOG_FP`](#env-AGENT_TURN_LOG_FP) | Debug/harness | computed |
| [`ANTHROPIC_API_KEY`](#env-ANTHROPIC_API_KEY) | LLM | `""` |
| [`API_KEY`](#env-API_KEY) | LLM | *(none)* |
| [`AUTH_SESSION_ABSOLUTE_TTL_SECONDS`](#env-AUTH_SESSION_ABSOLUTE_TTL_SECONDS) | Auth | `86400` |
| [`BARNACLE_URL`](#env-BARNACLE_URL) | Tests | `http://localhost:5001` |
| [`E2E_RUN_ID`](#env-E2E_RUN_ID) | Tests | `manual` |
| [`GLOBAL_SEARCH_SQL_LIMIT_BROAD`](#env-GLOBAL_SEARCH_SQL_LIMIT_BROAD) | Search | `120` |
| [`GLOBAL_SEARCH_SQL_LIMIT_NARROW`](#env-GLOBAL_SEARCH_SQL_LIMIT_NARROW) | Search | `50` |
| [`HARNESS_LOG_FP`](#env-HARNESS_LOG_FP) | Debug/harness | `logs/harness_<timestamp>.log` |
| [`HARNESS_TEXT_PREVIEW`](#env-HARNESS_TEXT_PREVIEW) | Debug/harness | `2000` |
| [`HISTORY_COMPACTION_RESERVE_TOKENS`](#env-HISTORY_COMPACTION_RESERVE_TOKENS) | Agent | `16384` |
| [`HISTORY_KEEP_VERBATIM_TOKENS`](#env-HISTORY_KEEP_VERBATIM_TOKENS) | Agent | `20000` |
| [`LLM_RETRY_BASE_DELAY_MS`](#env-LLM_RETRY_BASE_DELAY_MS) | Agent | `2000` |
| [`LLM_RETRY_MAX`](#env-LLM_RETRY_MAX) | Agent | `3` |
| [`MERGE_CONDA_ENV`](#env-MERGE_CONDA_ENV) | Merge | `qiita` |
| [`MERGE_RESULTS_DIR`](#env-MERGE_RESULTS_DIR) | Merge | computed |
| [`OPENAI_API_KEY`](#env-OPENAI_API_KEY) | LLM | *(none)* |
| [`PG_POOL_MAX_CONN`](#env-PG_POOL_MAX_CONN) | Storage | `8` |
| [`PG_POOL_MIN_CONN`](#env-PG_POOL_MIN_CONN) | Storage | `1` |
| [`PINNED_CHARS_PER_STUDY`](#env-PINNED_CHARS_PER_STUDY) | Context | `60000` |
| [`PINNED_INLINE_STUDIES`](#env-PINNED_INLINE_STUDIES) | Context | `5` |
| [`QIITA_BASE_DATA_DIR`](#env-QIITA_BASE_DATA_DIR) | Qiita | `""` |
| [`QIITA_CLASSIC_URL`](#env-QIITA_CLASSIC_URL) | Qiita | `https://qiita.ucsd.edu` |
| [`QIITA_CONFIG_FP`](#env-QIITA_CONFIG_FP) | Qiita | *(none)* → bundled test config |
| [`QIITA_CONTROL_PLANE_ALLOW_HTTP`](#env-QIITA_CONTROL_PLANE_ALLOW_HTTP) | Qiita | unset |
| [`QIITA_CONTROL_PLANE_URL`](#env-QIITA_CONTROL_PLANE_URL) | Qiita | *(none; required with `miint`)* |
| [`QIITA_EXPERIMENT_DB_PATH`](#env-QIITA_EXPERIMENT_DB_PATH) | Storage | computed |
| [`QIITA_EXPLORE_ALLOWED_ORIGINS`](#env-QIITA_EXPLORE_ALLOWED_ORIGINS) | Auth | `""` |
| [`QIITA_EXPLORE_CLIENT_IP_HEADER`](#env-QIITA_EXPLORE_CLIENT_IP_HEADER) | Auth | `""` |
| [`QIITA_EXPLORE_COOKIE_SECURE`](#env-QIITA_EXPLORE_COOKIE_SECURE) | Auth | `true` |
| [`QIITA_EXPLORE_LOGIN_KEY`](#env-QIITA_EXPLORE_LOGIN_KEY) | Auth | computed (temp dir) |
| [`QIITA_EXPLORE_LIMITER_DB`](#env-QIITA_EXPLORE_LIMITER_DB) | Auth | computed (temp dir) |
| [`QIITA_EXPLORE_LOGIN_METHODS`](#env-QIITA_EXPLORE_LOGIN_METHODS) | Auth | `classic,miint` |
| [`QIITA_EXPLORE_PUBLIC_ORIGIN`](#env-QIITA_EXPLORE_PUBLIC_ORIGIN) | Auth | `""` |
| [`QIITA_LOGINROCKET_URL`](#env-QIITA_LOGINROCKET_URL) | Qiita | `""` (keep unset) |
| [`QIITA_PUBLIC_LOGIN_URL`](#env-QIITA_PUBLIC_LOGIN_URL) | Qiita | computed |
| [`QIITA_TEST_MODEL`](#env-QIITA_TEST_MODEL) | Tests | unset |
| [`QIITA_WHOAMI_TIMEOUT_SECONDS`](#env-QIITA_WHOAMI_TIMEOUT_SECONDS) | Qiita | `3` |
| [`SAMPLE_SEARCH_DEEP_CANDIDATES`](#env-SAMPLE_SEARCH_DEEP_CANDIDATES) | Search | `500` |
| [`SAMPLE_SEARCH_DEFAULT_CANDIDATES`](#env-SAMPLE_SEARCH_DEFAULT_CANDIDATES) | Search | `40` |
| [`SAMPLE_SEARCH_PROBE_TIMEOUT_MS`](#env-SAMPLE_SEARCH_PROBE_TIMEOUT_MS) | Search | `15000` |
| [`SEARCH_CALLS_PER_MESSAGE`](#env-SEARCH_CALLS_PER_MESSAGE) | Agent | `5` |
| [`TRANSCRIPT_TOOL_RESULT_CHARS`](#env-TRANSCRIPT_TOOL_RESULT_CHARS) | Agent | `2000` |

Forty-four names are indexed here (2026-12-14). `QIITA_CONFIG_FP` is read by the vendored `qiita_core`; `BARNACLE_URL`, `E2E_RUN_ID` and `QIITA_TEST_MODEL` by the e2e tests; the rest by `config.py`, backend helpers or the CLI harness. The e2e login variables named above (`QIITA_TEST_EMAIL`, `QIITA_TEST_PASSWORD`, `QIITA_TEST_ORIGIN`, `QIITA_TEST_ALLOW_FAILED_LOGIN`) are test-only and not indexed. `PROJECT_SUMMARY_GEN_LIMIT`, once listed here as dead configuration, no longer exists anywhere in the code.

---

## Unsafe defaults and traps

**Must be set for a healthy production boot:**

1. **[`QIITA_CONFIG_FP`](#env-QIITA_CONFIG_FP)** — without it the vendored config manager quietly falls back to its bundled test config (`qiita_core/support_files/config_test.cfg`: `localhost`, database `qiita_test`), so nothing fails at start-up; queries just go to the wrong database or to none (TKT-113). `start_barnacle.sh` always exports it, but the value baked into both start scripts is a hardcoded path on one specific machine.
2. **[`OPENAI_API_KEY`](#env-OPENAI_API_KEY) or [`API_KEY`](#env-API_KEY)** — the OpenAI client is constructed with `api_key=None` if neither is set. Every NRP model call fails at request time.
3. **[`QIITA_EXPLORE_PUBLIC_ORIGIN`](#env-QIITA_EXPLORE_PUBLIC_ORIGIN)** (production) — without it, and with no `QIITA_EXPLORE_ALLOWED_ORIGINS`, the backend boots but every login and connect answers 503.
4. **[`QIITA_CONTROL_PLANE_URL`](#env-QIITA_CONTROL_PLANE_URL)** (with the qiita-miint login on, the default) — the control plane as the backend reaches it, `https://`. Unset or plain `http://` (without [`QIITA_CONTROL_PLANE_ALLOW_HTTP`](#env-QIITA_CONTROL_PLANE_ALLOW_HTTP)), the backend refuses to import; unreachable, every connect answers 503. Set [`QIITA_PUBLIC_LOGIN_URL`](#env-QIITA_PUBLIC_LOGIN_URL) too when the browser reaches it at a different address.

**Defaults that are wrong for production:**

| Variable | Default | Why it is wrong outside local dev |
|---|---|---|
| [`QIITA_EXPLORE_LIMITER_DB`](#env-QIITA_EXPLORE_LIMITER_DB) | per-user folder in the system temp dir | A temp directory can be cleaned. Set an explicit path on barnacle's local disk, in a folder only the backend's user can write — not `/ddn_scratch`, whose locking is what the separate file exists to avoid. |
| [`QIITA_EXPLORE_CLIENT_IP_HEADER`](#env-QIITA_EXPLORE_CLIENT_IP_HEADER) | `""` (safe) | Empty is correct until the proxy chain is fixed — see the trap below. |
| [`QIITA_BASE_DATA_DIR`](#env-QIITA_BASE_DATA_DIR) | `""` | Silently produces relative artifact paths that resolve against the gunicorn working directory. Fails as "file not found" far from the cause. |
| [`MERGE_CONDA_ENV`](#env-MERGE_CONDA_ENV) | `qiita` | Names a *local* conda env; the whole merge executor is dev-only by its own TODO. |
| [`PG_POOL_MAX_CONN`](#env-PG_POOL_MAX_CONN) | `8` | Per gunicorn worker. `start_barnacle.sh` runs 4 workers, so this pool's ceiling against Qiita's PostgreSQL is 32 connections. Add each worker's classic sign-in pool (`ThreadedConnectionPool(1, 4)`, `helpers/qiita_accounts.py`), the one remaining `TRN` connection (`sample_search._get_candidate_ids`), and a separate short-lived `ThreadedConnectionPool` per sample-search call. |
| [`QIITA_EXPLORE_COOKIE_SECURE`](#env-QIITA_EXPLORE_COOKIE_SECURE) | `true` (safe) | Correct by default. The trap is setting it `false` for loopback dev and shipping that `.env`. |

**The `QIITA_CONTROL_PLANE_URL` / `QIITA_CONTROL_PLANE_ALLOW_HTTP` trap.** Email is the link to every QiitaExplore account, so whatever answers `whoami` at this URL can name any email and open that account — classic-Qiita ones included. That is why there is no default (an old `http://127.0.0.1:8080` default was a loopback port any other user on a shared host like barnacle2 could bind while the real tunnel was down) and why plain HTTP is refused. Set `QIITA_CONTROL_PLANE_ALLOW_HTTP=true` only when the HTTP channel can't be taken over by anyone else: not a loopback port on a multi-user host, and not a network hop someone else can sit on. If neither https nor a private channel is available, turn the qiita-miint login off (`QIITA_EXPLORE_LOGIN_METHODS=classic`).

**The `QIITA_LOGINROCKET_URL` trap.** Leave it **unset** unless the wrap has been tested end to end in the deployment. It exists to route the qiita-miint login through LoginRocket `/logout` first, defeating a cached AuthRocket session that would otherwise complete login as the previously signed-in user. The master-era docs recorded that the logout-first wrap does not work when pointed at an external control-plane URL, and production ran with it unset. Setting it produces a login link that looks configured and can misbehave. The code path is real and tested (`backend/tests/test_miint_connect.py :: TestLoginUrl`); the deployment topology is what breaks it.

**The `QIITA_EXPLORE_CLIENT_IP_HEADER` trap.** The backend trusts this header's last entry completely. If any client can reach gunicorn with a header of that name it chose itself — including any other account on barnacle2, which can connect to `127.0.0.1` — it can rotate fake IPs to dodge the per-client block, or name a victim's IP to get that IP blocked. Set it only when the proxy in front of gunicorn accepts the real client IP from Cloudflare's ranges alone and **always overwrites** the header it forwards (Caddy: `trusted_proxies` with Cloudflare's ranges plus `client_ip_headers CF-Connecting-IP`; see [`../DEPLOYING.md`](../DEPLOYING.md)). In the nginx topology, nginx overwrites `X-Real-IP` with `$remote_addr`, which is only the real client when nothing proxies in front of nginx. Behind the kl-remote SSH tunnel without such a header, every request arrives from `127.0.0.1` — which is why the per-client limit is off by default.

---

## Model roster

Seven models in `ALLOWED_MODELS`, each with an entry in `MODEL_METADATA` (`backend/config.py`). `DEFAULT_MODEL` is `minimax-m2`. The budget column is derived, not stored — `backend/config.py :: context_budget_chars` computes `max(8000, int((context_tokens - 8000) * 3.5))`. The `8000` reserve and the `3.5` chars-per-token ratio are both literals in that function.

| Name | Provider | Tier | Size | Context (tokens) | Modalities | `forced_tool_choice` | Budget (chars) |
|---|---|---|---|---|---|---|---|
| `qwen3-small` | nrp | main | 27B | 1,000,000 | image, video | `"required"` | 3,472,000 |
| `deepseek-v4-flash` | nrp | evaluating | 304B | 1,048,576 | — | `"required"` | 3,642,016 |
| `glm-5` | nrp | evaluating | 744B | 300,000 | — | `"required"` | 1,022,000 |
| `minimax-m2` *(default)* | nrp | evaluating | 230B | 204,800 | — | `"required"` | 688,800 |
| `claude-haiku-4-5` | anthropic | main | — | 200,000 | image | — | 672,000 |
| `claude-sonnet-4-6` | anthropic | main | — | 200,000 | image | — | 672,000 |
| `claude-opus-4-8` | anthropic | evaluating | — | 200,000 | image | — | 672,000 |

Every model in the roster supports streaming tool calls; chat routes always call `stream_agent`. (A per-model `supports_tools` flag and a `model_supports_tools()` helper existed historically but were removed once nothing branched on them.)

`forced_tool_choice` decides how a study slash command forces its tool on an NRP model (`backend/helpers/forced_tool.py :: openai_tool_choice`). `"required"` sends `tool_choice: "required"`, `"named"` names the function, and unset sends no `tool_choice`. Claude models carry no flag: they always get Anthropic's named `tool_choice`. See [Appendix C](appendix-c-agent-tools-and-sse.md#forced-tools-study-slash-commands).

`provider` splits along a second axis: `backend/config.py :: get_client` returns the shared NRP `OpenAI` client for `provider: "nrp"`, and a freshly constructed `anthropic.Anthropic` for `provider: "anthropic"`. The agent loop has two separate implementations behind one signature — `_stream_anthropic_agent` versus the inline OpenAI loop in `backend/helpers/agent.py :: stream_agent`.

Unknown or empty model names fall back to `DEFAULT_MODEL` metadata in `get_client` and `context_budget_chars`.

---

## Non-env constants

These are literals in source. They cannot be changed without an edit and a restart. The narrative chapters explain *why* each value is what it is; this table only records what it is and where to find it.

| Constant | Value | Where defined | What it bounds |
|---|---|---|---|
| `max_iters` | `7` | `backend/helpers/agent.py :: stream_agent` (keyword default; the routes pass none) | Tool-call iterations per agent turn, both provider paths. Exhausting it logs `agent hit max_iters=%d without stopping`. |
| `max_iters` (harness) | `10` | `backend/agent_harness.py` | The CLI harness passes a larger budget than the web path. Harness runs are not representative of production turn limits. |
| `PINNED_STUDIES_PER_CHAT_CAP` | `10` | `backend/store/cache.py` | Studies pinnable to one chat. `pin_study_to_chat` returns `False` past the cap rather than raising. |
| keyword expansion cap | `80` | `backend/services/study_service.py :: expand_keyword_variants` (`return expanded[:80]`) | Applied **after** expansion, which runs in three tiers: every direct term first, then plural/singular variants, then domain-synonym group members. So with up to 80 direct terms, the cap cuts only variants and synonyms; no direct term is lost. |
| `_MAX_KEYWORDS_PER_PROBE` | `10` | `backend/helpers/sample_search.py` | Keywords and field filters per per-study JSONB probe; both lists are sliced to it. |
| probe `statement_timeout` | `15000` ms | `backend/helpers/sample_search.py`, from `SAMPLE_SEARCH_PROBE_TIMEOUT_MS` | Server-side kill for a single sample probe. Listed here because the value reads like a literal — it is the env default. |
| sample-search candidates | `40` / `500` | `backend/config.py`, via `SAMPLE_SEARCH_DEFAULT_CANDIDATES` / `SAMPLE_SEARCH_DEEP_CANDIDATES` | Normal vs. deep fan-out width. Also env-tunable. |
| probe `pool_size` | `16` | `backend/helpers/sample_search.py` (function default) | Ceiling on probe concurrency; actual workers are `min(len(candidate_ids), pool_size)`. Independent of `PG_POOL_MAX_CONN` — this pool is created per call. |
| probe wall-clock timeout | `max(30, len(candidate_ids) * 0.4)` s | `backend/helpers/sample_search.py` | Computed, not literal — scales with candidate count, floored at 30 seconds. |
| conversation history window | `10` | `backend/helpers/llm_helpers.py :: _normalize_messages` (`messages[-10:]`) | Most recent messages sent to the LLM — but only on the paths that don't replay stored turns: the CLI harness, and `llm_chat` / `llm_chat_stream` (the `/pin` acknowledgement, a project chat's first message). Web agent turns instead replay every stored turn since the last compaction, with its saved tool exchange, and summarize older turns when over budget (`backend/helpers/chat_history.py :: prepare_history`; see the `HISTORY_*` variables). |
| `_STUDY_HEADER_TTL_SECONDS` | `3600` | `backend/helpers/qiita_fetch.py` | TTL on the in-process memo of study headers. Per gunicorn worker — 4 workers means up to 4 independent caches. |
| `_STUDY_DETAIL_CACHE_TTL_HOURS` | `6` | `backend/store/cache.py` | TTL on the SQLite `study_detail_cache` table. Hardcoded; there is no env override. |
| `REPORT_SAMPLE_LIMIT` | `200` | `backend/config.py` | Samples in a study report's widget payload (`/report` and the report tools' `ui_payload`). It is only a floor for the text the model reads: that fetch is `max(200, budget_chars // 120)` samples — 500 at the default `PINNED_CHARS_PER_STUDY` (`backend/helpers/pinned_context.py :: _build_full_samples_block`). Defined among the env-driven constants but is a plain literal — the only one in that block. |
| `_MAX_STUDIES` | `5` | `backend/store/merge_crud.py` | Studies per merge workspace. `add_study_to_workspace` returns `None` past it; the route turns that into `400 "Workspace already has 5 studies (maximum)"`. |
| merge subprocess timeout | `600` s | `backend/helpers/merge_executor.py` | Wall clock for the `conda run` merge subprocess. |
| tool `limit` defaults and clamps | `search_studies` `10`, clamped `1…10`; `search_by_sample` `8`, `1…20`; `search_project_studies` `10`, `1…20`; `get_study_report` takes no limit | `backend/helpers/agent_tools.py` | The `limit` argument the model may pass. `search_studies`'s cap bounds only what the model and the chat cards see; the full ranked list rides `ui_payload.all_result_studies` to the results panel. |
| LLM client timeout | `300.0` s | `backend/config.py` | Applied to both the NRP `OpenAI` client and every `anthropic.Anthropic` client. |
| `SESSION_COOKIE_NAME` | `__Host-qe_sid` (Secure on) / `qe_sid` | `backend/config.py` | Session cookie name. Follows `QIITA_EXPLORE_COOKIE_SECURE`; not otherwise configurable. |
| `DEVICE_COOKIE_NAME` | `__Host-qe_dev` (Secure on) / `qe_dev` | `backend/config.py` | Known-device cookie name; same rule. |
| login body cap | 8 KB (`_MAX_LOGIN_BODY`) | `backend/routes/auth_routes.py` | `POST /api/auth/login` and `POST /api/auth/connect`: over it by `Content-Length` → 413 before parsing; the body is then read with a bounded read, so a chunked body is capped too. |
| qiita-miint token shape | `qk_` + 30–128 of `[A-Za-z0-9_-]` (`_TOKEN_RE`) | `backend/routes/auth_routes.py` | `POST /api/auth/connect`: anything else → 401 without calling `whoami`. |
| `whoami` slot wait | 0.5 s, 1 call per worker (`_SLOT_WAIT_SECONDS`, `_slot`) | `backend/helpers/qiita_client.py` | Past it, connect answers 503 "The server is busy" with `Retry-After: 2`. |
| `whoami` circuit breaker | 3 transient failures → 30 s open (`_BREAKER_FAILS`, `_BREAKER_OPEN_SECONDS`) | `backend/helpers/qiita_client.py` | Per worker. While open, connect answers 503 "Qiita-Miint is unreachable — try again shortly." without calling. Any non-transient answer resets the count. |
| per-email login delay | 5 free attempts per 15 min, then 2^(n−5) s, max 300 s | `backend/helpers/login_limiter.py` (`EMAIL_FREE_ATTEMPTS`, `WINDOW_SECONDS`, `MAX_DELAY_SECONDS`) | Progressive delay per email; cleared by a success. |
| per-client login block | 30 failed attempts per 15 min → 900 s | `backend/helpers/login_limiter.py` (`CLIENT_MAX_ATTEMPTS`, `CLIENT_BLOCK_SECONDS`) | Only with `QIITA_EXPLORE_CLIENT_IP_HEADER` set. A success takes its attempt back. |
| known-device lifetime | 30 days (`DEVICE_TTL_SECONDS`) | `backend/helpers/login_limiter.py` | How long a browser stays exempt from both login limits: 30 days from when its device cookie was issued. A later login through that device extends the server-side record but does not re-issue the cookie, so the browser drops it on the original schedule. |
| known-device failure cap | 10 (`DEVICE_MAX_FAILURES`) | `backend/helpers/login_limiter.py` | Attempts through one device without a success before the normal limits apply to it. |
| bcrypt slot wait | 0.5 s, 1 check per worker | `backend/helpers/qiita_accounts.py` (`_BCRYPT_WAIT_SECONDS`, `_bcrypt_slot`) | Past it, login answers 503 with `Retry-After: 2`. |
| account-read timeouts | connect 5 s, statement 5 s | `backend/helpers/qiita_accounts.py :: _get_pool` | The login / re-check pool (`ThreadedConnectionPool(1, 4)` per worker, read-only transactions). |
| account-read circuit breaker | 3 failures → 30 s open | `backend/helpers/qiita_accounts.py` (`_BREAKER_FAILS`, `_BREAKER_OPEN_SECONDS`) | Per worker. While open, login and re-checks fail fast as "unreachable". |
| Qiita re-check interval | 300 s (`RECHECK_SECONDS`) | `backend/helpers/auth_middleware.py` | How stale a classic session's `last_verified_at` may get before a request re-reads the account. qiita-miint sessions are never re-checked. |
| Qiita outage grace | 3600 s (`RECHECK_GRACE_SECONDS`) | `backend/helpers/auth_middleware.py` | How long a classic session is served after its last good check while Qiita's database is unreachable; then 503. |
| gunicorn topology | 4 workers × 2 threads, `gthread`, 120 s timeout | `qiita_explore/start_barnacle.sh` | Process model. Multiplies every per-worker cache and pool above. |
| nginx proxy read timeout | `120` s | `qiita_explore/nginx.conf` | Must stay ≥ the gunicorn timeout or long SSE streams are cut by the proxy. `proxy_buffering off` is what makes SSE stream at all. |

---

## System prompts

Three prompt strings live as module-level literals at the bottom of `backend/config.py`.

**`STUDY_TOOLS_PROMPT`** — a shared fragment appended to both chat prompts. It says when to call each of the 13 study, aggregation, workspace and export tools, and to comment on a widget in a few sentences rather than re-list its rows.

**`GLOBAL_CHAT_SYSTEM_PROMPT`** — global discovery chat (`global_chat_routes.py`, `agent_harness.py`): agent turns and the global `/pin` acknowledgement. Carries the agent operating manual for `search_studies` dimension slots, the data-type mapping, and the search budget ("You may call search_studies up to 5 times per user message").

**`PROJECT_CHAT_SYSTEM_PROMPT`** — project chat (`chat_routes.py`): agent turns, the project `/pin` acknowledgement, and the first message of `api_create_chat`. States that only studies currently saved in the workspace are accessible; public Qiita search is unavailable; the workspace report/pin tools reject IDs outside membership. After the shared fragment it adds that the study tools work only on workspace studies (`add_to_workspace` and `create_workspace` excepted).

The old shared non-agent prompt, `CHAT_SYSTEM_PROMPT`, no longer exists.

**The distinction that matters: prompt instructions are advisory; the tool schema is mechanical.** "You may call search_studies up to 5 times per user message" is a request the model may ignore. What actually enforces it is code — both agent loops count executed searches (`search_calls_used`) and, once `SEARCH_CALLS_PER_MESSAGE` is reached, `_tools_within_search_budget` **removes the search tools from the schema** on subsequent iterations, so a sixth call is not merely discouraged but unrepresentable. The same split applies throughout: the prompt asks for a `limit`, `backend/helpers/agent_tools.py` clamps it (`search_studies` to `1…10`); the prompt asks the model not to over-narrow, the backend pools all slots into one ranked query regardless. When behavior must hold, look for it in the schema and the loop, not the prose. See [`05-agent.md`](05-agent.md).

All three are import-time constants. Editing them requires a restart, and none is exposed through any API.

---

## See also

- [`09-operations.md`](09-operations.md) — deployment, the start scripts, nginx, and what to check when the backend misbehaves.
- [`01-architecture.md`](01-architecture.md) — the layers these settings tune and how requests move through them.
- [`05-agent.md`](05-agent.md) — the tool-calling loop, the tool schemas, and the advisory/mechanical split described above.
