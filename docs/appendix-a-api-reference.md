# Appendix A — API Reference

Complete reference for the QiitaExplore HTTP surface: 76 routes (counted from `@app.route`, 2026-12-14), all under `/api/`. `grep -n "@app.route" backend/routes/*.py` is the authority.

This appendix is the single source of truth for the HTTP surface. It is derived directly from the nine route modules in `backend/routes/` plus the auth guard in `backend/helpers/auth_middleware.py`. If an endpoint is not listed here, it does not exist; if the behavior described here disagrees with the code, the code is right and this file needs updating.

---

## Conventions

### Base path

Every route is registered under `/api/`. The Flask app is constructed in `backend/run.py :: app`, which imports all nine route modules solely for their `@app.route` side effects. There are no blueprints — every view function is registered on the bare `app` object. The one non-`/api/` route is Flask's built-in `/static/<path:filename>` (endpoint `static`), which `Flask(__name__)` adds on its own; it is not public, so a caller without a session gets **401**, and `backend/` has no `static/` folder for it to serve.

Backend runs under Gunicorn (`qiita_explore/start_barnacle.sh`) on port 5001 when the checkout is on `master`, and on 5002 on any other branch (`qiita_explore/detect_env.sh`). CORS is enabled with `supports_credentials=True` against `config.ALLOWED_ORIGINS`.

### Auth: default-deny

Two `before_request` hooks are registered together by `backend/helpers/auth_middleware.py :: register_auth_middleware`:

1. `_load_session` — reads the session cookie (`__Host-qe_sid`, or `qe_sid` when `QIITA_EXPLORE_COOKIE_SECURE` is off), resolves it to a session row, and sets `g.user_id` / `g.session_row`. On a classic-Qiita session it re-reads the classic-Qiita account every 5 minutes and, if the password changed or the account is gone or unverified, revokes every session of that account (qiita-miint ones included); a qiita-miint session is not re-checked itself. A session whose login method is switched off is revoked (signed out for good) — see [Login-time failures and the Qiita re-check](#login-time-failures-and-the-qiita-re-check).
2. `_require_auth` — default-deny. Any endpoint not in the public set gets **401** when `g.user_id` is `None`.

**Exactly five endpoints are public**, matched by **exact Flask endpoint name** — never by path prefix. From `backend/helpers/auth_middleware.py :: PUBLIC_ENDPOINTS`:

- `api_auth_login`
- `api_auth_connect`
- `api_auth_login_url`
- `api_auth_login_key`
- `api_auth_me`

A login method switched off by `QIITA_EXPLORE_LOGIN_METHODS` keeps its endpoints in this set; their handlers answer **404** (`classic`: `api_auth_login`; `miint`: `api_auth_connect`, `api_auth_login_url`), and that method's existing sessions are revoked on their next request.

Note that `api_auth_logout` lives under `/api/auth/` but is **not** public — it requires a session and the CSRF header like everything else. The comment in the source is explicit that prefix matching is the hole this guard exists to close.

`OPTIONS` requests bypass both hooks. Requests to unrouted paths (`request.endpoint is None`) fall through to Flask's normal 404.

### Login-time failures and the Qiita re-check

`POST /api/auth/login` reads `qiita.qiita_user` once. If classic Qiita's database can't be read (or the per-worker circuit breaker is open), login returns **503** `{"error": "Qiita's user database is unreachable — try again shortly."}`. A wrong password or unknown email returns **401** `{"error": "Incorrect email or password."}`.

`POST /api/auth/connect` calls qiita-miint's `whoami` once. If qiita-miint can't be reached (timeout, connection error, 5xx or any other unexpected answer, or the per-worker circuit breaker is open), connect returns **503** `{"error": "Qiita-Miint is unreachable — try again shortly."}`; if this worker is already mid-`whoami`, **503** `{"error": "The server is busy — try again in a moment."}` with `Retry-After: 2`. A token qiita-miint rejects returns **401** `{"error": "invalid or unrecognized Qiita token"}`.

Mid-session, on a classic-Qiita session (`source = 'qiita-classic'`) only, `_load_session` re-reads the account when the session's `last_verified_at` is more than 5 minutes old; a failed re-check revokes every session of that account. A qiita-miint session (`qiita-miint`, or production's older `paste`) is never re-checked itself and lasts to its 24-hour ceiling unless that happens. If the database can't be read, the session keeps working for up to 1 hour after its last good check; after that **every** request on that session — public endpoints included — gets **503** with `Retry-After: 30` until Qiita answers again, except `POST /api/auth/logout`, which still revokes it. The session is not revoked by an outage. See [`02-authentication.md`](02-authentication.md#following-qiita-the-re-check).

### CSRF

Every `POST`, `PUT`, `PATCH`, and `DELETE` to a non-public endpoint requires an `X-CSRF-Token` header whose value matches the session's stored `csrf_token`, compared with `hmac.compare_digest`. A missing or mismatched token yields **403** `{"error": "CSRF token missing or invalid"}`. An absent stored token also fails closed.

Clients get the token from `api_auth_login` or `api_auth_connect` (on sign-in) or `api_auth_me` (on rehydrate).

### Error envelope

Errors are a flat JSON object with a single `error` key holding a human-readable string:

```json
{ "error": "Project not found" }
```

There is no error code, type, or nested detail field in the general case. A few deviations exist:

- `api_auth_login` adds `retry_after` (seconds) to its **429**, and `"unverified": true` to its **403**.
- `api_auth_connect` answers **409** for an email that moved between qiita-miint accounts; the body is the usual `{"error": …}`.
- Several merge/validate handlers add a plural `errors` array alongside `error` — see `submit_merge_job`.

Some handlers pass the raw exception text through as `str(e)` (notably `api_study_detail`, `search`, `api_search_facets`, `api_first_studies`, `api_sample_detail`, `get_artifact_samples`). Treat those strings as diagnostic, not stable.

### SSE

Exactly two endpoints stream. Both are `POST` and both return `text/event-stream`:

- `POST /api/projects/<project_id>/chats/<chat_id>/message/stream`
- `POST /api/global-chats/<chat_id>/message/stream`

The response is built by `backend/helpers/request_utils.py :: sse_response`, which sets `mimetype='text/event-stream'` plus headers `Cache-Control: no-cache` and `X-Accel-Buffering: no`. Frames are emitted by `backend/helpers/llm_helpers.py :: _sse` in the form `event: <name>\ndata: <json>\n\n`. Bare `: keepalive\n\n` comment lines are interleaved at points where a slow step could otherwise idle the connection.

Validation failures (bad `report_study_id`, missing `message`, unknown chat) are returned as ordinary JSON with a 4xx status **before** the stream opens. Once the stream is open the status is already 200, so downstream failures arrive as an `error` event rather than an HTTP error.

---

## Summary table

### Auth — `backend/routes/auth_routes.py` (6)

| Method | Path | Flask endpoint | Auth | Purpose |
|---|---|---|---|---|
| POST | `/api/auth/login` | `api_auth_login` | public | Classic-Qiita email + password → session cookie |
| GET | `/api/auth/login-key` | `api_auth_login_key` | public | Public key + one-time challenge the sign-in forms seal to |
| GET | `/api/auth/login-url` | `api_auth_login_url` | public | The qiita-miint login page that issues a `qk_` token |
| POST | `/api/auth/connect` | `api_auth_connect` | public | qiita-miint `qk_` token → session cookie |
| GET | `/api/auth/me` | `api_auth_me` | public | Current identity, or `{anonymous: true}`; both carry `qiita_url` and `login_methods` |
| POST | `/api/auth/logout` | `api_auth_logout` | session | Revoke the session and clear the cookie |

Both logins reach the same account for the same email ([`02-authentication.md`](02-authentication.md#one-account-per-email)). Removed 2026-10-12, now **404**: `GET /api/auth/legacy-default`, `POST /api/auth/claim-default`.

### Studies — `backend/routes/study_routes.py` (10)

| Method | Path | Flask endpoint | Auth | Purpose |
|---|---|---|---|---|
| GET | `/api/studies/<int:study_id>` | `api_get_study` | session | One public study's header (title, abstract, PI, counts) by id alone |
| GET | `/api/studies/<int:study_id>/detail` | `api_study_detail` | session | Preps, artifacts, artifact graph, samples |
| GET | `/api/studies/<int:study_id>/sample-preps` | `api_study_sample_preps` | session | "Group by prep" headers: each public prep's data type and sample count |
| GET | `/api/studies/<int:study_id>/preps/<prep_id>/samples` | `api_study_prep_samples` | session | One prep's samples (`none` = samples in no prep), fetched when its group is expanded |
| GET | `/api/studies/<int:study_id>/samples/<path:sample_id>` | `api_sample_detail` | session | All metadata fields for one sample |
| POST | `/api/search` | `search` | session | Browse search: regex planner, relevance ranking, facet filters |
| GET | `/api/search/facets` | `api_search_facets` | session | PI / data-type / year-added option lists for the Browse filters |
| GET | `/api/systems` | `api_systems` | session | Live health probe of every allowed model |
| GET | `/api/settings` | `api_get_settings` | session | Whether the server has an Anthropic key (read-only; `POST` removed, TKT-042) |
| GET | `/api/studies/first` | `api_first_studies` | session | First N public GOLD studies for the browse grid |

### Projects — `backend/routes/project_routes.py` (8)

| Method | Path | Flask endpoint | Auth | Purpose |
|---|---|---|---|---|
| GET | `/api/projects` | `api_list_projects` | session | List the caller's projects |
| POST | `/api/projects` | `api_create_project` | session | Create a project |
| GET | `/api/projects/<project_id>` | `api_get_project` | session | One project with its studies and chats |
| DELETE | `/api/projects/<project_id>` | `api_delete_project` | session | Delete a project |
| POST | `/api/projects/<project_id>/studies` | `api_add_study` | session | Add a study, enrich in background |
| POST | `/api/projects/<project_id>/studies/enrich-all` | `api_enrich_all_studies` | session | Re-enrich every study in a project |
| DELETE | `/api/projects/<project_id>/studies/<int:study_id>` | `api_remove_study` | session | Remove a study from a project |
| POST | `/api/projects/<project_id>/preload` | `api_project_preload` | session | Warm the full-samples cache |

### Project chats — `backend/routes/chat_routes.py` (9)

| Method | Path | Flask endpoint | Auth | Purpose |
|---|---|---|---|---|
| POST | `/api/projects/<project_id>/chats` | `api_create_chat` | session | Create a chat, optionally answering a first message |
| GET | `/api/projects/<project_id>/chats/<chat_id>` | `api_get_chat` | session | One chat with messages |
| PATCH | `/api/projects/<project_id>/chats/<chat_id>` | `api_update_chat` | session | Rename, pin or archive a chat |
| DELETE | `/api/projects/<project_id>/chats/<chat_id>` | `api_delete_chat` | session | Delete a chat |
| POST | `/api/projects/<project_id>/chats/<chat_id>/move-to-project` | `api_move_chat_to_project` | session | Move a chat to another of the caller's projects |
| POST | `/api/projects/<project_id>/chats/<chat_id>/remove-from-project` | `api_remove_chat_from_project` | session | Move a project chat out to the global chats |
| POST | `/api/projects/<project_id>/chats/<chat_id>/message/stream` | `api_chat_message_stream` | session | **SSE** project chat turn |
| POST | `/api/projects/<project_id>/chats/<chat_id>/pinned/<int:study_id>` | `api_pin_project_chat_study` | session | Pin a study to a project chat |
| DELETE | `/api/projects/<project_id>/chats/<chat_id>/pinned/<int:study_id>` | `api_unpin_project_chat_study` | session | Unpin a study |

### Global chats — `backend/routes/global_chat_routes.py` (9)

| Method | Path | Flask endpoint | Auth | Purpose |
|---|---|---|---|---|
| GET | `/api/global-chats` | `api_list_global_chats` | session | List global chats |
| POST | `/api/global-chats` | `api_create_global_chat` | session | Create a global chat |
| GET | `/api/global-chats/<chat_id>` | `api_get_global_chat` | session | One global chat with messages |
| PATCH | `/api/global-chats/<chat_id>` | `api_update_global_chat` | session | Rename, pin or archive a global chat |
| DELETE | `/api/global-chats/<chat_id>` | `api_delete_global_chat` | session | Delete a global chat |
| POST | `/api/global-chats/<chat_id>/move-to-project` | `api_move_global_chat_to_project` | session | Move a global chat into a project |
| POST | `/api/global-chats/<chat_id>/message/stream` | `api_global_chat_message_stream` | session | **SSE** global chat turn (agentic) |
| POST | `/api/global-chats/<chat_id>/pinned/<int:study_id>` | `api_pin_global_chat_study` | session | Pin a study to a global chat |
| DELETE | `/api/global-chats/<chat_id>/pinned/<int:study_id>` | `api_unpin_global_chat_study` | session | Unpin a study |

### Merge — `backend/routes/merge_routes.py` (14)

| Method | Path | Flask endpoint | Auth | Purpose |
|---|---|---|---|---|
| GET | `/api/merge-workspaces` | `list_merge_workspaces` | session | List merge workspaces |
| POST | `/api/merge-workspaces` | `create_merge_workspace` | session | Create a workspace (**201**) |
| GET | `/api/merge-workspaces/<workspace_id>` | `get_merge_workspace` | session | One workspace with its study slots |
| DELETE | `/api/merge-workspaces/<workspace_id>` | `delete_merge_workspace` | session | Delete a workspace |
| PATCH | `/api/merge-workspaces/<workspace_id>` | `patch_merge_workspace` | session | Rename a workspace |
| POST | `/api/merge-workspaces/<workspace_id>/studies` | `add_study_to_merge_workspace` | session | Add a **public** study slot, max 5 (**201**) |
| DELETE | `/api/merge-workspaces/<workspace_id>/studies/<int:study_id>` | `remove_study_from_merge_workspace` | session | Remove a study slot |
| PATCH | `/api/merge-workspaces/<workspace_id>/studies/<int:study_id>` | `update_merge_workspace_study` | session | Set chosen artifacts / sample filter |
| GET | `/api/merge-workspaces/<workspace_id>/validate` | `validate_merge_workspace` | session | Compatibility check + merge preview |
| GET | `/api/merge-workspaces/<workspace_id>/samples` | `get_workspace_samples` | session | Per-study BIOM sample counts |
| GET | `/api/merge-workspaces/<workspace_id>/studies/<int:study_id>/samples` | `get_workspace_study_samples` | session | Paged samples with metadata |
| POST | `/api/merge-workspaces/<workspace_id>/jobs` | `submit_merge_job` | session | Validate and queue a merge job (**202**) |
| GET | `/api/merge-workspaces/<workspace_id>/jobs` | `get_workspace_jobs` | session | List jobs for a workspace |
| GET | `/api/merge-jobs/<job_id>` | `poll_merge_job` | session | Poll one job's status |

### Artifacts — `backend/routes/artifact_routes.py` (5)

Every artifact route serves **public artifacts of public studies only** (TKT-043). See [Artifacts](#artifacts).

| Method | Path | Flask endpoint | Auth | Purpose |
|---|---|---|---|---|
| GET | `/api/artifacts/<int:artifact_id>/samples` | `get_artifact_samples` | session | Sample IDs + metadata for a public BIOM artifact |
| POST | `/api/artifacts/sample-counts` | `get_artifact_sample_counts` | session | Batch `{artifact_id: count}`, public artifacts only |
| GET | `/api/artifacts/<int:artifact_id>/files/<int:filepath_id>/download` | `download_artifact_file` | session | Download one file from a public artifact |
| GET | `/api/artifacts/<int:artifact_id>/fastq-manifest` | `download_fastq_manifest` | session | QIIME 2 manifest (TSV) of a public artifact's per-sample FASTQ paths |
| GET | `/api/merge-jobs/<job_id>/download` | `download_merge_result` | session | Download a finished merge tarball |

### Aggregations — `backend/routes/aggregation_routes.py` (14)

| Method | Path | Flask endpoint | Auth | Purpose |
|---|---|---|---|---|
| GET | `/api/aggregations` | `api_list_aggregations` | session | The caller's aggregations, studies and checked-row counts embedded — including chats' temporary ones (`chat_id` / `chat_scope` set), which the frontend keeps out of the tab |
| POST | `/api/aggregations` | `api_create_aggregation` | session | Create an aggregation (`{name}`) |
| PATCH | `/api/aggregations/<aggregation_id>` | `api_update_aggregation` | session | Rename (`{name}`) |
| PATCH | `/api/aggregations/<aggregation_id>/studies/<int:study_id>` | `api_set_study_file_filter` | session | Save that study's Data type / Processing / Artifact `file_filter` |
| GET | `/api/aggregations/<aggregation_id>/file-facets` | `api_aggregation_file_facets` | session | How many checked rows the export would contain; with `?study_id=`, that study's picker options |
| DELETE | `/api/aggregations/<aggregation_id>` | `api_delete_aggregation` | session | Delete (cascades to studies and rows) |
| POST | `/api/aggregations/<aggregation_id>/studies` | `api_add_study_to_aggregation` | session | Add a whole study — every (sample, artifact) row checked |
| GET | `/api/aggregations/<aggregation_id>` | `api_get_aggregation` | session | One aggregation (the chat re-reads one a tool changed) |
| POST | `/api/aggregations/<aggregation_id>/save` | `api_save_chat_aggregation` | session | `{name}`: keep a chat's temporary aggregation — named, detached from the chat, listed in the tab |
| POST | `/api/aggregations/<aggregation_id>/studies/<int:study_id>/undo-add` | `api_undo_chat_aggregation_add` | session | Undo one `add_to_chat_aggregation` from its `{was_new, added_artifacts, prev_artifacts, prev_filter}` |
| DELETE | `/api/aggregations/<aggregation_id>/studies/<int:study_id>` | `api_remove_study_from_aggregation` | session | Remove a study and its checked rows |
| GET | `/api/aggregations/<aggregation_id>/studies/<int:study_id>/samples` | `api_aggregation_study_samples` | session | One page of the study's rows — a row is a (sample, artifact) pair, its artifact fixing its prep — files-first under the study's `file_filter`, with `selected`/`prep_id`/`file`/`fastq`/`fasta`/`data_types`; `?group=prep`, `?sort=prep\|artifact&dir=` |
| PATCH | `/api/aggregations/<aggregation_id>/studies/<int:study_id>/samples` | `api_set_aggregation_rows` | session | Check / uncheck rows (`add` / `remove` of `{sample_id, artifact_id}`, or `select`) |
| GET | `/api/aggregations/<aggregation_id>/export.<ext>` | `download_aggregation_export` | session | The checked rows' sequence files, each study under its own `file_filter`, as `csv` / `tsv` / `xlsx` |

### Chat exports — `backend/routes/export_routes.py` (1, added 2026-10-09)

| Method | Path | Flask endpoint | Auth | Purpose |
|---|---|---|---|---|
| GET | `/api/chat-exports/<export_id>.<ext>` | `download_chat_export` | session (owner only) | A CSV / TSV made by the chat's `export_table` tool (`ext` is `csv` or `tsv`; either works for any export). `samples` / `files` exports are rebuilt from Qiita at each download; **404** for an unknown export, another user's, or a study no longer public; **500** `{"error": "Could not build the export"}` when rebuilding it fails (the exception is logged, not returned) |

---

## Auth

### api_auth_login_key

`GET /api/auth/login-key` — public, `Cache-Control: no-store`.

```json
{ "key_id": "3f9c…", "public_key": "<base64 SPKI, RSA-3072>", "alg": "RSA-OAEP-256+A256GCM",
  "challenge": "<expiry+random, signed>", "expires_in": 120 }
```

The key login and connect secrets are sealed to, with a fresh challenge (stateless: nothing is written). Each challenge works once, for 120 s. Key file unusable → **503** `{"error": "Sign-in is unavailable right now — try again shortly."}`. (`backend/routes/auth_routes.py :: api_auth_login_key`, `backend/helpers/login_crypto.py`)

### api_auth_login

`POST /api/auth/login` — public.

Signs in with a classic-Qiita email and password, checked against `qiita.qiita_user` in classic Qiita's PostgreSQL. It and `api_auth_connect` are the only endpoints that mint a session cookie. With `classic` not in `QIITA_EXPLORE_LOGIN_METHODS` it answers **404** before any check.

Request (`Content-Type: application/json`, with an `Origin` header):

```json
{ "envelope": { "key_id": "…", "challenge": "…", "wrapped_key": "<b64>", "iv": "<b64>", "ciphertext": "<b64>" } }
```

The envelope seals `{"email": …, "password": …}`. The secret travels sealed: the browser encrypts the payload to the backend's key from [`api_auth_login_key`](#api_auth_login_key) and sends only the envelope ([`02-authentication.md`](02-authentication.md#secrets-sealed-in-the-browser)).

Behavior, in order — the first failing check answers:

1. **Body size.** `Content-Length` over 8 KB → **413** `{"error": "request too large"}`, before parsing.
2. **JSON only.** Not `application/json` → **415** `{"error": "JSON body required"}`.
3. **Origin.** `Origin` must equal `config.PUBLIC_ORIGIN` (`QIITA_EXPLORE_PUBLIC_ORIGIN`) or one entry of `config.ALLOWED_ORIGINS`, else **403** `{"error": "origin not allowed"}`. A `Sec-Fetch-Site` header, when sent, must be `same-origin` — or `same-site` for a dev origin from `ALLOWED_ORIGINS` only (else the same 403). With neither setting configured → **503** `{"error": "Login is not configured on this server."}`.
4. **Bounded read.** The body is read with a hard limit of 8 KB + 1 bytes, so a chunked body (no `Content-Length` for step 1) that runs over → **413**. Not a JSON object → **415**.
4b. **Sealed secret.** A plain `password` field → **400** `{"error": "This sign-in page is out of date — reload it."}`. Challenge expired, or sealed to an older key → **409** `{"error": "The sign-in form expired — try again.", "expired": true}`. Malformed, tampered with or replayed → **400**. This worker already decrypting for 0.5 s → **503** `{"error": "The server is busy — try again in a moment."}` with `Retry-After: 2`. Key or single-use record unusable → **503**. Not counted toward any limit.
5. **Format.** An email that can't be a Qiita email (over 254 characters, non-ASCII, not exactly one `@`, whitespace or control characters inside) or a password outside Qiita's rule (8–1024 characters, ASCII, no space or backslash) → **401** `{"error": "Incorrect email or password."}`. Not counted toward any limit.
6. **Limits** (`helpers/login_limiter.py`): a blocked email or client → **429** `{"error": "Too many attempts — try again in N minutes.", "retry_after": <seconds>}` with a `Retry-After` header. A valid known-device cookie for this account skips both (up to 10 attempts in a row without a success). Limiter storage unusable → **503**.
7. **Account and password.** Unknown email or wrong password → **401** with the same text as step 5 (an unknown email still costs one bcrypt check). Qiita's database unreachable or circuit open → **503** `{"error": "Qiita's user database is unreachable — try again shortly."}`. This worker already busy with a bcrypt check → **503** `{"error": "The server is busy — try again in a moment."}` with `Retry-After: 2`.
8. **Unverified** account (level id 5), after the correct password → **403** `{"error": "Verify your email on Qiita first.", "unverified": true}`. No session.
9. **Success.** Clears this email's attempt counter (and takes this attempt back off the client's failure count), finds or creates the account for the email and refreshes its level (`store/auth_store.py :: resolve_user(email, level=…)` — one account per email, shared with qiita-miint), purges expired sessions, and creates the session. If a valid session cookie was already present, the prior session is revoked in the same transaction.

On success, sets the session cookie — `__Host-qe_sid` (or `qe_sid` when `QIITA_EXPLORE_COOKIE_SECURE` is off): `HttpOnly`, `SameSite=Lax`, `Secure` per config, `path=/`, no `Domain`, `max_age = AUTH_SESSION_ABSOLUTE_TTL_SECONDS`. Unless the browser already holds a valid known-device cookie for this account, it also sets one — `__Host-qe_dev` (or `qe_dev`), same attributes, 30 days. Returns:

```json
{ "user_id": "q3f9…", "email": "someone@ucsd.edu", "level": "user", "csrf_token": "..." }
```

The password is never logged, stored, or echoed back. Full treatment in [`02-authentication.md`](02-authentication.md#the-checks-in-order).

`backend/routes/auth_routes.py :: api_auth_login`

### api_auth_login_url

`GET /api/auth/login-url` — public.

Returns `{"url": "<QIITA_PUBLIC_LOGIN_URL>/api/v1/auth/login"}`, the qiita-miint control plane's login entry, which ends on a page showing a `qk_` access token. When `QIITA_LOGINROCKET_URL` is set, the URL is wrapped as `<QIITA_LOGINROCKET_URL>/logout?redirect_uri=<url-encoded login URL>`, so a cached AuthRocket session can't complete the login as whoever signed in last (see the trap in [appendix D](appendix-d-configuration.md#env-QIITA_LOGINROCKET_URL)). With `miint` not in `QIITA_EXPLORE_LOGIN_METHODS` → **404**. No `Origin` check: it only returns configured URLs and changes nothing. (`backend/routes/auth_routes.py :: api_auth_login_url`)

### api_auth_connect

`POST /api/auth/connect` — public.

Signs in with a qiita-miint access token, checked once with qiita-miint's `whoami`. With `miint` not in `QIITA_EXPLORE_LOGIN_METHODS` → **404** before any check.

Request (`Content-Type: application/json`, with an `Origin` header):

```json
{ "envelope": { "key_id": "…", "challenge": "…", "wrapped_key": "<b64>", "iv": "<b64>", "ciphertext": "<b64>" } }
```

The envelope seals `{"token": "qk_…"}`. The secret travels sealed: the browser encrypts the payload to the backend's key from [`api_auth_login_key`](#api_auth_login_key) and sends only the envelope ([`02-authentication.md`](02-authentication.md#secrets-sealed-in-the-browser)).

Behavior, in order — the first failing check answers:

1–4b. **The same front checks as `api_auth_login`** (same code): body over 8 KB → **413**; not JSON → **415**; `Origin` / `Sec-Fetch-Site` not allowed → **403**, or **503** with no origin configured; bounded read, not a JSON object → **413** / **415**; the sealed envelope (a plain `token` field → **400**; expired → **409**; invalid or replayed → **400**).
5. **Token shape.** Not a string matching `qk_[A-Za-z0-9_-]{30,128}` once stripped → **401** `{"error": "That isn't a Qiita-Miint access token (qk_…)."}`. `whoami` is not called.
6. **`whoami`** (`helpers/qiita_client.py`, `GET <QIITA_CONTROL_PLANE_URL>/api/v1/auth/whoami`, Bearer token, `QIITA_WHOAMI_TIMEOUT_SECONDS`, default 3 s): a `401`, or a `200` for a non-human (anonymous or service) principal → **401** `{"error": "invalid or unrecognized Qiita token"}`. A timeout, connection error, 5xx, other status or non-JSON body — or the per-worker circuit breaker open (3 transient failures → 30 s without calling) → **503** `{"error": "Qiita-Miint is unreachable — try again shortly."}`. One call per worker at a time: waiting over 0.5 s for it → **503** `{"error": "The server is busy — try again in a moment."}` with `Retry-After: 2`.
7. **Principal.** `principal_idx` not an integer → **502** `{"error": "unexpected identity response from Qiita"}`.
8. **Email.** The reported email must pass the same rule as classic login (`helpers/emails.py :: normalize_email`) and carry no leading or trailing whitespace, else **401** `{"error": "This Qiita-Miint account's email can't be used to sign in here."}`.
9. **Principal still matches.** The email's account (`resolve_user(email, principal_idx=…)` — the same account a classic login with that email reaches) already has a *different* qiita-miint principal recorded → **409** `{"error": "This email's QiitaExplore account belongs to a different Qiita-Miint account. Sign in with classic Qiita instead."}`. The address moved between qiita-miint accounts; refusing stops the new holder inheriting the first person's data.
10. **Success.** Records the principal on the account if it has none and no other account holds it (or creates the account), purges expired sessions, and creates a session with `source = 'qiita-miint'` and no `password_fp`. If a valid session cookie was already present, the prior session is revoked in the same transaction. A failed connect leaves it untouched.

No login limits apply (a token can't be guessed). On success, sets the session cookie exactly as `api_auth_login` does (no known-device cookie) and returns the same shape:

```json
{ "user_id": "q3f9…", "email": "someone@ucsd.edu", "level": null, "csrf_token": "..." }
```

`level` is `null` until the account has signed in with classic Qiita. The token is never logged, stored, or echoed back. Full treatment in [`02-authentication.md`](02-authentication.md#the-qiita-miint-login).

`backend/routes/auth_routes.py :: api_auth_connect`

### api_auth_me

`GET /api/auth/me` — public.

Returns `{"anonymous": true, "qiita_url": "https://qiita.ucsd.edu", "login_methods": ["classic", "miint"]}` when there is no session, or when the session resolves to a user row that no longer exists. Otherwise returns `{user_id, email, level, csrf_token, qiita_url, login_methods}`, with `csrf_token` read from the session row. `qiita_url` is `QIITA_CLASSIC_URL`; the classic sign-in card links its "Forgot password?" and "Create a Qiita account" to it. `login_methods` is `QIITA_EXPLORE_LOGIN_METHODS` as a list; the login page shows a card only for a listed method. This is the rehydrate path on page load. Like every endpoint except logout, it answers **503** when the caller's session is past the 1-hour Qiita-outage grace. (`backend/routes/auth_routes.py :: api_auth_me`)

### api_auth_logout

`POST /api/auth/logout` — session + CSRF.

Revokes the session row if present and deletes the cookie. Returns `{"ok": true}`. Not public: a caller with no valid session gets 401 from the guard before the handler runs. It is the one route that still works on a session past the Qiita-outage grace. (`backend/routes/auth_routes.py :: api_auth_logout`)

### Removed

`GET /api/auth/legacy-default` and `POST /api/auth/claim-default` were removed on 2026-10-12 with `store/legacy_claim.py`. They now return **404**.

---

## Studies

### api_get_study

`GET /api/studies/<int:study_id>` — session. One study's header by id alone, with no project or search context: the same row the Browse grid shows (`study_title`, `study_abstract`, `study_alias`, PI and lab-person fields, `num_samples`, `data_types`, `num_preps`, `year`, `is_gold`), read through `search_studies_with_sql(custom_sql_where="s.study_id = %s", limit=1)`. **404** `{"error": "Study not found or not public"}` when `is_study_public` is false, and **404** `{"error": "Study not found"}` if the search returns no row. (`backend/routes/study_routes.py :: api_get_study`)

### api_study_detail

`GET /api/studies/<int:study_id>/detail` — session.

The heaviest read in the app, and the one place the multi-layer `study_detail_cache` is assembled. Returns **404** `{"error": "Study not found or not public"}` when `is_study_public(study_id)` is false, and **500** with `str(e)` if the Qiita fetch raises.

Cache assembly proceeds in four stages, each of which can hit or miss and writes back on miss (the samples stage reads the cache only when the preps stage hit):

1. **Preps + artifacts** — from `preps_json` / `artifacts_json`, else `_fetch_study_detail_from_qiita`.
2. **Artifact graph** — from `artifact_graph_json`. A cached graph is discarded as stale if it has no artifact nodes, if artifact nodes lack a `filepaths`, `visibility` or `paths_v` key, or if job nodes lack `command_params`, then re-fetched via `fetch_artifact_graph`. A failed or empty fetch is returned as `[]` and not cached. Artifact nodes carry `visibility` (`public` / `private` / `sandbox` / `archived`); the study view's chart hides `archived` ones, which Qiita leaves with no parent link.
3. **Prep metadata** — from `prep_metadata_json`, else fanned out over a `ThreadPoolExecutor` (max 8 workers) calling `_fetch_prep_metadata_summary` per prep id, and merged into each prep dict in place. Cached only when every prep's summary came back non-empty (`{}` is a failed read).
4. **Samples** — from `samples_json` / `total_samples`, else `_fetch_study_samples(study_id, limit=200)`. A malformed cached blob falls back to a live fetch. Since 2026-10 the live fetch reads `qiita.sample_{id}` directly by its primary key (`WHERE sample_id <> 'qiita_sample_column_names' ORDER BY sample_id LIMIT %s`) instead of joining `study_sample`, which made it extract JSON for every sample before keeping 200 (AGP: 12.4 s → 0.1 s). `total_samples` still counts `qiita.study_sample`. `_fetch_full_sample_metadata` reads the same way.

A fifth step populates `samples_context` (the LLM context text) when absent. The response is then filtered to what this viewer may see: public preps and artifacts only (TKT-105). An artifact whose files may hold human reads comes with `files_locked: "human_reads"`, empty `filepaths` and a null `full_path`, unless the viewer is the study's owner, a shared user or a Qiita admin (`helpers/artifact_access.py`). Because the body differs per viewer, it is sent with `Cache-Control: private, no-store`. Response:

```json
{
  "study_id": 10317, "preps": [], "artifacts": [],
  "artifact_graph": [], "samples": [], "total_samples": 1234,
  "cached": true
}
```

Each sample also carries `prep_ids`, the public preps it belongs to (`helpers/study_samples.py :: prep_membership`). It is not part of the cached `samples_json`: it is read fresh on every call (`helpers/study_detail.py :: get_study_detail`).

**Only what Qiita shows a non-owner** (TKT-043, TKT-105): `preps` holds the preps with a public artifact, `artifacts` and `artifact_graph` the public artifacts, and the graph's job nodes only the steps that lead to one. A kept node whose parent was left out has `parent_node_id` `null`. Visibility is read live (`qiita_fetch.py :: public_artifact_ids`, `public_prep_ids`), not from the cache.

`cached` reflects only whether the **preps/artifacts** stage hit — the other stages can still have missed and re-fetched. Samples are capped at 200 regardless of `total_samples`.

`backend/routes/study_routes.py :: api_study_detail`

### api_study_sample_preps

`GET /api/studies/<int:study_id>/sample-preps` — session. The group headers for the study card's "Group by prep": `{"groups": [{"prep_id", "data_type", "num_samples"}, ...]}`, one per prep with a public artifact, ascending by prep id, then a `{"prep_id": null, "data_type": null, "num_samples": n}` entry for the study's samples in no such prep (left out when there are none). Built from `helpers/study_samples.py :: prep_groups`, which reads prep membership through `prep_membership` — only public preps, checked live (TKT-105). **404** `{"error": "Study not found or not public"}` for a non-public study. (`backend/routes/study_routes.py :: api_study_sample_preps`)

### api_study_prep_samples

`GET /api/studies/<int:study_id>/preps/<prep_id>/samples?limit=500` — session. One group's samples, fetched when the group is expanded. `prep_id` is an integer, or `none` for the samples in no public prep; `limit` is clamped to 1–500 (default 500). Returns:

```json
{ "prep_id": 1134, "total": 812, "limit": 500,
  "samples": [{ "sample_id": "…", "anonymized_name": "…", "collection_timestamp": "…",
                "env_package": "…", "prep_ids": [1134] }] }
```

Samples are in sample-id order, the first `limit` of `total` (`helpers/study_samples.py :: fetch_prep_samples`). **404** for a non-public study; **400** `{"error": "Invalid prep id or limit"}` when `prep_id` isn't an integer or `none`, or `limit` isn't an integer. (`backend/routes/study_routes.py :: api_study_prep_samples`)

### api_sample_detail

`GET /api/studies/<int:study_id>/samples/<path:sample_id>` — session.

Returns `{"sample_id": "...", "fields": {...}}` for one sample, reading `sample_values` from `qiita.sample_{study_id}`. Drops the internal `qiita_study_id` key. **404** for a non-public study or an unknown sample; **500** with `str(e)` on query failure. `sample_id` uses `<path:>` so it may contain slashes. (`backend/routes/study_routes.py :: api_sample_detail`)

### search

`POST /api/search` — session + CSRF.

The browse-grid search. A regex planner (`browse_query_to_sql` — no LLM, despite the module name) turns the text into a SQL `WHERE` fragment; optional facet filters narrow it; results are ranked by relevance.

Request (`filters` and every key inside it are optional; `{"query": q}` alone still works):

```json
{ "query": "550 mouse gut", "deep_search": true,
  "filters": { "pis": ["Rob Knight"], "data_types": ["16S"], "year_min": 2012, "year_max": 2020 } }
```

An optional `tags` list of strings (e.g. `["GOLD"]`) is merged, deduplicated, into the tags the planner detects in the query text ("gold studies"), and passed to `search_studies_with_sql(tags=...)`; the Browse UI does not send it. Empty `query` **with no filters** → **400** `{"error": "Query is required"}`. Empty `query` with filters is filter-only browsing (LIMIT 120, ordered by sample count). A non-integer `year_min`/`year_max` → **400**. `pis` is capped at 50 names, `data_types` at 20; an inverted year range is swapped.

Behavior:

1. `browse_query_to_sql(user_query)` returns a plan dict with `where_clause`, `params`, `search_limit`, `keywords`, `study_ids`, `id_only`, `phrase`, `applied_filters`, and PI resolution metadata. Bare integers are study IDs, never keywords; an `id_only` plan is exactly `s.study_id = ANY(%s)`.
2. `build_browse_filter_where` ANDs PI names / year bounds into that WHERE (`sp_pi.name = ANY(%s)`, `EXTRACT(YEAR FROM s.first_contact) >= / <= %s`); data types pass through `search_studies_with_sql(data_types=...)`.
3. `search_studies_with_sql(...)` runs the text search with expanded keywords as `relevance_keywords` (title 30, alias 15, PI 20, abstract 10 per hit, +1000 for a study whose id was in the query, +25 when the whole query appears in the title). PI veto applies only when `resolve_pi` finds a match in `study_person`.
4. When `deep_search` is true **and** the plan is not `id_only` **and** there are terms to probe, a second pass runs `search_studies_by_sample_meta` over per-study `sample_{id}` JSONB, bounded by `SAMPLE_SEARCH_DEEP_CANDIDATES` (default 500) and narrowed by the filters' data types / PIs / years. Merged rows are then gated exactly by `study_passes_browse_filters` and re-ranked by `finalize_search_results` (same weights, +1 per keyword with a sample-metadata hit).

Response echoes the plan, the PI `applied_filters`, and the normalised `filters` (`null` when none were sent); every row carries `year` (year the study was added to Qiita):

```json
{
  "results": [{ "study_id": 550, "study_title": "…", "year": 2015, "relevance": 1030, "...": "..." }],
  "sql_query": { "keywords": ["mouse", "gut"], "study_ids": [550], "id_only": false, "phrase": "mouse gut",
                 "applied_filters": { "pi": { "input": [], "resolved": [], "veto_applied": false } } },
  "applied_filters": { "pi": { "input": [], "resolved": [], "veto_applied": false } },
  "filters": { "pis": ["Rob Knight"], "data_types": ["16S"], "year_min": 2012, "year_max": 2020 },
  "count": 1
}
```

Any exception is caught, traceback-printed, and returned as **500** with `str(e)`.

`backend/routes/study_routes.py :: search`

### api_search_facets

`GET /api/search/facets` — session.

Option lists for the Browse filter pickers, over public studies only, recomputed at most every 6 h per Gunicorn worker (`services/browse_filters.py :: get_search_facets`). PIs are grouped by `study_person.name` — the same column the `pis` filter matches on.

```json
{
  "pis": [{ "name": "Rob Knight", "count": 312 }],
  "years": { "min": 2011, "max": 2026 },
  "data_types": [{ "name": "16S", "count": 1450 }]
}
```

`backend/routes/study_routes.py :: api_search_facets`

### api_systems

`GET /api/systems` — session.

Live health check of every model in `config.ALLOWED_MODELS`. Not cached — each call actually hits the LLM endpoint.

For every model in `ALLOWED_MODELS`, `_probe_model` issues a real one-token completion (`"Hi"`, `max_tokens=1`, `timeout=15`) and times it. Any exception marks the model `"down"`; the elapsed time is still reported. All probes run concurrently on a `ThreadPoolExecutor` sized to the model count, so wall time is roughly the slowest probe, bounded near the 15s timeout.

Results are merged with `MODEL_METADATA` and sorted with `tier == "main"` models first, then alphabetically. Returns a JSON **array**, not an object:

```json
[ { "name": "minimax-m2", "status": "ok", "latency_ms": 412, "provider": "nrp", "tier": "evaluating", "...": "..." } ]
```

Because this fans out a live request per model on every call, it is a page-load-sensitive endpoint.

`backend/routes/study_routes.py :: api_systems`

### api_get_settings

`GET /api/settings` — session.

Returns `{"anthropic_key_set": <bool>}`: true when a key is stored in the `meta` table (`anthropic_api_key`, written before 2026-10-12) or `ANTHROPIC_API_KEY` is set in the server's `.env`. The key value itself is never returned. The frontend disables the Claude models when it is false. (`backend/routes/study_routes.py :: api_get_settings`)

`POST /api/settings` was removed on 2026-10-12 (TKT-042): it let any signed-in user replace the one shared key. It now answers **405**. The key can only be changed on the server.

### api_first_studies

`GET /api/studies/first?limit=20` — session.

Backs the initial browse grid. Returns `{"results": [], "count": N, "limit": N}`: public studies tagged **GOLD** in `qiita.per_study_tags`, ordered by `study_id`, each row the study header plus `is_gold: true` (`helpers/qiita_fetch.py :: first_studies`). Both the route's echoed `limit` and `first_studies` clamp it to 1–100 and fall back to 20 for non-numeric input; they differ only for a negative number, which the echo reports as 20 while the query uses 1. **500** with `str(e)` on failure. (`backend/routes/study_routes.py :: api_first_studies`)

---

## Projects

### api_list_projects

`GET /api/projects` — session. Returns `{"projects": [...]}` scoped to `g.user_id`. Each row carries `project_id`, `name`, `created_at`, `updated_at`, `studies_count`, `chats_count`. (`backend/routes/project_routes.py :: api_list_projects`)

### api_create_project

`POST /api/projects` — session + CSRF. Body `{"name": "..."}`; blank or missing becomes `"Untitled"`. Returns the created project object, or **500** `{"error": "Failed to create workspace"}`. (`backend/routes/project_routes.py :: api_create_project`)

### api_get_project

`GET /api/projects/<project_id>[?include_archived=1]` — session. Returns the project with its `studies` array and its `chats`, each chat with its `messages`; archived chats are left out unless `include_archived` is `1` or `true` (`backend/store/crud.py :: get_project`). **404** if the project does not exist *or* is owned by another user — `get_project` is owner-scoped with no cross-user fallback. (`backend/routes/project_routes.py :: api_get_project`)

### api_delete_project

`DELETE /api/projects/<project_id>` — session + CSRF. Returns `{"ok": true}` unconditionally; deleting an unknown or unowned project is a silent no-op reported as success. The project's studies and chats go by cascade, and its chats' temporary aggregations and chat exports are deleted with them (`backend/store/crud.py :: delete_project`). (`backend/routes/project_routes.py :: api_delete_project`)

### api_add_study

`POST /api/projects/<project_id>/studies` — session + CSRF.

Body `{"study": {"study_id": 10317, ...}}`. Missing `study` or `study_id` → **400**. A non-public study → **403** `{"error": "Study is not public and cannot be added"}`. Unknown project → **404**. A project that already holds 20 studies (`store/crud.py :: PROJECT_STUDIES_CAP`) → **400** `{"error": "Workspace has reached the maximum of 20 studies"}`.

Returns the updated project immediately, then submits `helpers/workspace_studies.py :: enrich_study_in_project` to the shared background executor. This is what the no-refresh sidebar pattern consumes: the response body carries the new state, so the client patches React state rather than re-fetching. (`backend/routes/project_routes.py :: api_add_study`)

### api_enrich_all_studies

`POST /api/projects/<project_id>/studies/enrich-all` — session + CSRF.

Re-fetches sample counts and prep detail for every study in a project. Unlike `api_add_study`, this endpoint **blocks** until the background work finishes.

No request body. **404** if the project is not found or not owned. For each study with a non-null `study_id`, `enrich_study_in_project` is submitted to `_bg_executor`, then every future is awaited with `f.result(timeout=30)` in a loop, with exceptions swallowed per future.

Two consequences worth knowing before calling it from the UI:

- The executor has 4 workers, and the timeouts are sequential rather than shared. A project of N studies can therefore block substantially longer than 30 seconds in aggregate.
- A future that times out is swallowed, so the enrichment may still be running in the background when the response returns. The `updated` count reports futures **submitted**, not enrichments that succeeded.

Per study, `helpers/workspace_studies.py :: enrich_study_in_project` counts `qiita.study_sample` rows, resolves preps from the detail cache or Qiita and keeps only the public ones (TKT-105), derives `data_types` as a sorted comma-joined string, writes `num_samples` / `num_preps` / `preps_json` back to `project_studies`, then populates `samples_context` if absent. Both cache steps are wrapped in bare `except Exception: pass`.

Response:

```json
{ "ok": true, "updated": 4, "project": { } }
```

`project` is a fresh `get_project` read, so it reflects whatever enrichment had committed by the time the response was built.

`backend/routes/project_routes.py :: api_enrich_all_studies`

### api_remove_study

`DELETE /api/projects/<project_id>/studies/<int:study_id>` — session + CSRF. Returns the updated project, or **404** if `remove_study_from_project` returns `None`. Removing the study also unpins it from every chat in the project (`backend/store/crud.py :: remove_study_from_project`). (`backend/routes/project_routes.py :: api_remove_study`)

### api_project_preload

`POST /api/projects/<project_id>/preload` — session + CSRF. Fire-and-forget cache warm: submits `_get_or_fetch_full_samples(sid, 500)` per study to the background executor. **404** for an unknown project. Returns `{"queued": [10317, 550]}` — study ids submitted, not completed. Non-integer study ids are skipped silently. (`backend/routes/project_routes.py :: api_project_preload`)

---

## Project Chats

> **There is no list-chats endpoint for project chats**, unlike global chats which have `GET /api/global-chats`. A project's chats are returned inline by `GET /api/projects/<project_id>` — see `backend/store/crud.py :: get_project`, which attaches them. The frontend relies on that and never requests a separate list.

### api_create_chat

`POST /api/projects/<project_id>/chats` — session + CSRF. Body accepts `message` or `first_message`, plus optional `model` and `title`. **404** for an unknown project. When a first message is present the handler runs a **blocking, non-streaming** `llm_chat` turn with project study context and persists both messages before responding. A `title`/`first_message` passed here is treated as user-set and never replaced by the background LLM-titling job (that job only runs from the streaming turn path — see [`06-streaming-and-chat.md`](06-streaming-and-chat.md)). Returns the full chat object. (`backend/routes/chat_routes.py :: api_create_chat`)

### api_get_chat

`GET /api/projects/<project_id>/chats/<chat_id>` — session. Returns the chat with `messages` and `pinned_studies`. **404** if not found for this user. (`backend/routes/chat_routes.py :: api_get_chat`)

### api_update_chat

`PATCH /api/projects/<project_id>/chats/<chat_id>` — session + CSRF. Body: any of `{"title": "...", "pinned": true, "archived": false}`. None of the three → **400** `{"error": "title, pinned, or archived is required"}`; a `title` that isn't a non-empty string → **400** `{"error": "title must be a non-empty string"}`. The fields sent are applied one after another — title (cut to 60 characters), then pinned, then archived, each setting or clearing its `pinned_at` / `archived_at` — and each is owner-scoped: a miss → **404** `{"error": "Chat not found"}`. Returns `{"chat_id", …}` plus only the fields sent, as stored: `title`, `is_pinned`, `is_archived`. (`backend/routes/chat_routes.py :: api_update_chat`)

### api_delete_chat

`DELETE /api/projects/<project_id>/chats/<chat_id>` — session + CSRF. Returns `{"ok": true}` unconditionally. (`backend/routes/chat_routes.py :: api_delete_chat`)

### api_move_chat_to_project

`POST /api/projects/<project_id>/chats/<chat_id>/move-to-project` — session + CSRF. Body `{"project_id": "<target>"}`; missing → **400** `{"error": "project_id is required"}`. A single owner-scoped `UPDATE` re-points the chat at the target project; its messages, pins, aggregation and exports are keyed by the chat's id, so they come along untouched. **404** `{"error": "Chat or target workspace not found"}` when either the chat (in the source project) or the target project isn't the caller's. Returns the moved chat, as `api_get_chat` would. A pinned study that isn't in the target project stays pinned but stops showing, since project-scope pin reads are filtered by the chat's current project (`backend/store/chat_move.py :: move_chat_to_project`). (`backend/routes/chat_routes.py :: api_move_chat_to_project`)

### api_remove_chat_from_project

`POST /api/projects/<project_id>/chats/<chat_id>/remove-from-project` — session + CSRF. No body. Moves a project chat out to the global chats in one SQLite transaction, keeping its `chat_id`: inserts the global chat row (title, pin and archive state carried over), copies every message with its `ui_payload`, re-scopes its pinned studies, temporary aggregation and chat exports, then deletes the project chat and its messages (`backend/store/chat_move.py :: move_project_chat_to_global`). The copy leaves out each message's `model_transcript` and the chat's compaction state and context usage, so the moved chat loses its replayable tool exchanges and starts compaction over (TKT-111). **404** `{"error": "Chat not found"}`. Returns the new global chat, as `api_get_global_chat` would. (`backend/routes/chat_routes.py :: api_remove_chat_from_project`)

### api_chat_message_stream

`POST /api/projects/<project_id>/chats/<chat_id>/message/stream` — session + CSRF. **SSE.**

One of the two streaming endpoints. Request:

```json
{ "message": "compare the two 16S studies", "model": "minimax-m2",
  "report_study_id": null, "pin_study_ids": null }
```

`content` is accepted as an alias for `message`. Parsed by `backend/helpers/request_utils.py :: parse_chat_stream_body`, which returns **400** for a non-integer `report_study_id`, a `pin_study_ids` that is not a list of integers, or an empty message. **404** if the chat is not found. All of these precede the stream.

The route then hands the turn to `backend/helpers/chat_turn.py :: stream_chat_turn`, the generator both chat streams share, passing in the project's own pieces as callables: `build_context`, `report_guard` and `persist`. The generator opens with a keepalive and then takes exactly one of three branches:

**Pin branch** (`pin_study_ids` present) — delegates to `stream_pin_flow` with `SCOPE_PROJECT`, which emits `step_start`/`step_done` for `pin_studies` and `deep_context`, then `llm_generate` plus `token` events. Terminates with `done` carrying the full `pinned_studies` list and `pinned_study_meta`, and returns early.

**Report branch** (`report_study_id` present) — the route's `report_guard` rejects studies not in the project's current membership with `step_start`/`step_done` and a streamed `token` refusal (no `ui` event). Member studies delegate to `stream_samples_report`.

**Normal branch** — saves the user's message first, then runs the route's `build_context`: emits `build_context`, builds project study context, and merges detected/pinned study ids for deep context (a `deep_context` step). It replays the chat's stored turns, compacting older ones with the model when they no longer fit (a `compaction` step), then delegates to `stream_agent` with `PROJECT_TOOL_SCHEMAS` and `PROJECT_CHAT_SYSTEM_PROMPT`. Agent events (`agent_start`, `segment_*`, `token`) are forwarded and accumulated into segments for persistence, as described under [the global stream](#api_global_chat_message_stream); the agent's own `step_start` / `step_done` (retries, forced synthesis) and `context_usage` events are forwarded too.

Every branch ends with `done` = `{chat_id, persisted: true, title}`, plus `pinned_studies` and `pinned_study_meta` on a pin turn and on an agent turn that produced segments. The pin and report branches save the user and assistant messages together at the end. The normal branch saves the assistant message after the agent finishes; on a Stop (the client disconnects) or an exception it saves whatever partial text and segments it has.

Exceptions inside the generator are logged and surfaced as an `error` event carrying `friendly_llm_error(e, model)`. Because headers are already sent, the HTTP status stays 200.

Note that the project studies used for context come from `get_project_studies_only(project_id)`, which is not user-scoped — the ownership guarantee for this route comes from the preceding `get_chat(project_id, user_id, chat_id)` check.

`backend/routes/chat_routes.py :: api_chat_message_stream`

### api_pin_project_chat_study

`POST /api/projects/<project_id>/chats/<chat_id>/pinned/<int:study_id>` — session + CSRF. **404** if the chat is not found. Validation and the 10-pin cap live in `_pin_studies_validated`; the answer is built by `backend/helpers/request_utils.py :: pin_response`. A pin that lands returns `{"ok": true, "invalid": [], "rejected": [], "pinned_studies": [...], "pinned_study_meta": [...]}` with the full post-pin list. One that doesn't returns **409** with `ok: false`, the same lists and an `error`: `"Study <id> is not part of this workspace, is private, not found, or has no accessible data"` for an invalid study, or `"Pin limit reached (10 studies per chat)"` at the cap. (`backend/routes/chat_routes.py :: api_pin_project_chat_study`)

### api_unpin_project_chat_study

`DELETE /api/projects/<project_id>/chats/<chat_id>/pinned/<int:study_id>` — session + CSRF. **404** if the chat is not found. Returns `{"ok": true, "pinned_studies": [...], "pinned_study_meta": [...]}`. (`backend/routes/chat_routes.py :: api_unpin_project_chat_study`)

---

## Global Chats

### api_list_global_chats

`GET /api/global-chats[?include_archived=1]` — session. Returns `{"chats": [...]}` for `g.user_id`, pinned chats first; archived chats are left out unless `include_archived` is `1` or `true`. (`backend/routes/global_chat_routes.py :: api_list_global_chats`)

### api_create_global_chat

`POST /api/global-chats` — session + CSRF. Body `{"title": "..."}`, optional. Returns the chat object, or **500** `{"error": "Failed to create global chat"}`. (`backend/routes/global_chat_routes.py :: api_create_global_chat`)

### api_get_global_chat

`GET /api/global-chats/<chat_id>` — session. Returns the chat with `messages` (including persisted `ui_payload`) and `pinned_studies`. **404** if not found. (`backend/routes/global_chat_routes.py :: api_get_global_chat`)

### api_update_global_chat

`PATCH /api/global-chats/<chat_id>` — session + CSRF. The global-chat twin of [`api_update_chat`](#api_update_chat): any of `{"title", "pinned", "archived"}`, the same **400** cases, **404** `{"error": "Chat not found"}` for an unknown or unowned chat, and `{"chat_id", …}` plus the fields sent. (`backend/routes/global_chat_routes.py :: api_update_global_chat`)

### api_delete_global_chat

`DELETE /api/global-chats/<chat_id>` — session + CSRF. Returns `{"ok": true}` unconditionally. (`backend/routes/global_chat_routes.py :: api_delete_global_chat`)

### api_move_global_chat_to_project

`POST /api/global-chats/<chat_id>/move-to-project` — session + CSRF. Body `{"project_id": "<target>"}`; missing → **400** `{"error": "project_id is required"}`. The mirror of [`api_remove_chat_from_project`](#api_remove_chat_from_project): one transaction moves the chat, its messages, pins, temporary aggregation and chat exports into the project, keeping its `chat_id`, with the same loss of `model_transcript` and compaction state (TKT-111). **404** `{"error": "Chat or workspace not found"}` when the chat or the target project isn't the caller's. Returns the new project chat, as `api_get_chat` would (`backend/store/chat_move.py :: move_global_chat_to_project`). (`backend/routes/global_chat_routes.py :: api_move_global_chat_to_project`)

### api_global_chat_message_stream

`POST /api/global-chats/<chat_id>/message/stream` — session + CSRF. **SSE.**

The second streaming endpoint. Request:

```json
{ "message": "find shotgun studies of soil", "model": "minimax-m2",
  "deep_search": false,
  "report_study_id": null, "pin_study_ids": null }
```

Shares `parse_chat_stream_body` with the project stream, so the same **400** cases apply; **404** for an unknown chat.

Both streams also accept `"force_tool": {"name", "args", "text"}`, sent by the study slash commands (`/preps`, `/graph`, …). `parse_force_tool` validates it, and **400** covers:
- it isn't a JSON object;
- it is combined with `report_study_id` / `pin_study_ids`;
- it serializes to more than 2048 bytes;
- the name isn't a study tool the chat offers, or is `resolve_study` (the server runs that one itself);
- `args` isn't an object, or holds an arg that isn't that tool's own;
- `text` isn't a string, or is over 500 characters;
- `args.study_id` isn't an integer.

See [`05-agent.md`](05-agent.md#slash-commands-force-a-tool-added-2026-10).

Like the project stream, the route hands the turn to `backend/helpers/chat_turn.py :: stream_chat_turn`, with `SCOPE_GLOBAL`, `TOOL_SCHEMAS` and `GLOBAL_CHAT_SYSTEM_PROMPT`. The pin and report branches behave as in the project stream, except that there is no `report_guard`, so `/report` isn't limited to member studies (a non-public study still gets only a "no accessible data" step). In the normal branch the user's message is saved first, and only then does the route's `build_context` run, building pinned context (a `pinned_reports` step) when the chat has pinned studies.

`stream_chat_turn` translates `stream_agent`'s events onto the wire: `agent_start`, `token`, `segment_tool_call {name, label, args}`, and `segment_tool_result {name, label, detail, ui_payload}`, plus `step_start` / `step_done` (history compaction, retries, forced synthesis) and `context_usage`. In parallel it accumulates a segments list — text runs are flushed into `{"type": "text", ...}` entries whenever a tool call interrupts them, and each tool segment is matched back to its result by scanning for the first not-yet-`done` segment with the same `name`. On completion the segments are frozen into the persisted `ui_payload`, with the turn's wall time in whole seconds (the chat's "Worked for Ns"):

```json
{ "kind": "agent_segments", "segments": [ {"type": "text"}, {"type": "tool"} ], "elapsed_s": 14 }
```

The matching is by segment name, which carries the full provider call id (`tool_{name}_{call_id}`), so each result attaches to its own invocation even when the same tool is called twice.

`done` carries the chat's current title, so the sidebar can show an auto-title. An agent turn that produced segments also re-reads the pin list, so the frontend can sync tool-triggered pins:

```json
{ "chat_id": "a1b2c3d4", "persisted": true, "title": "Shotgun soil studies",
  "pinned_studies": [10317], "pinned_study_meta": [ { "study_id": 10317, "...": "..." } ] }
```

The assistant message is saved after the agent finishes, with that `ui_payload` and the turn's tool transcript. On a Stop (the client disconnects) or an exception, whatever text and segments have accumulated are saved as a partial turn.

Errors surface as an `error` event with `friendly_llm_error(e, model)`. Full event payload documentation lives in `appendix-c-agent-tools-and-sse.md`.

`backend/routes/global_chat_routes.py :: api_global_chat_message_stream`

### api_pin_global_chat_study

`POST /api/global-chats/<chat_id>/pinned/<int:study_id>` — session + CSRF. **404** if the chat is not found. Otherwise answers exactly as [`api_pin_project_chat_study`](#api_pin_project_chat_study) does — `{ok: true, invalid, rejected, pinned_studies, pinned_study_meta}`, or **409** with `ok: false` and an `error` (`"Study <id> is private, not found, or has no accessible data"`, or the pin limit). (`backend/routes/global_chat_routes.py :: api_pin_global_chat_study`)

### api_unpin_global_chat_study

`DELETE /api/global-chats/<chat_id>/pinned/<int:study_id>` — session + CSRF. **404** if the chat is not found. Returns `{"ok": true, "pinned_studies": [...], "pinned_study_meta": [...]}`. (`backend/routes/global_chat_routes.py :: api_unpin_global_chat_study`)

---

## Merge

### list_merge_workspaces

`GET /api/merge-workspaces` — session. Returns a JSON **array** of workspace rows for `g.user_id`, ordered by `updated_at` descending. Study slots are not included. (`backend/routes/merge_routes.py :: list_merge_workspaces`)

### create_merge_workspace

`POST /api/merge-workspaces` — session + CSRF. Body `{"name": "..."}`; blank becomes `"Untitled Merge"`. Returns the new workspace with an empty `studies` array and status **201**. (`backend/routes/merge_routes.py :: create_merge_workspace`)

### get_merge_workspace

`GET /api/merge-workspaces/<workspace_id>` — session. Returns the workspace with hydrated `studies` slots. **404** `{"error": "Not found"}` if missing or owned by another user. (`backend/routes/merge_routes.py :: get_merge_workspace`)

### delete_merge_workspace

`DELETE /api/merge-workspaces/<workspace_id>` — session + CSRF. Returns `{"deleted": "<workspace_id>"}`, or **404** when `delete_workspace` reports no rows affected. (`backend/routes/merge_routes.py :: delete_merge_workspace`)

### patch_merge_workspace

`PATCH /api/merge-workspaces/<workspace_id>` — session + CSRF. Body `{"name": "..."}`; blank → **400** `{"error": "name required"}`. Returns `{"workspace_id": ..., "name": ...}` echoing the request. `rename_workspace` returns `None` and its result is not checked, so renaming a nonexistent or unowned workspace returns 200 with no 404 — see the closing findings. (`backend/routes/merge_routes.py :: patch_merge_workspace`)

### add_study_to_merge_workspace

`POST /api/merge-workspaces/<workspace_id>/studies` — session + CSRF.

Body `{"study_id", "study_title", "data_types", "num_samples"}`. Missing `study_id` → **400**; a non-integer one → **400** `{"error": "study_id must be an integer"}`. A study that isn't public → **404** `{"error": "Study not found or not public"}` (TKT-043 — any verified Qiita user can reach this). Unknown/unowned workspace → **404**. At the 5-study cap → **400** `{"error": "Workspace already has 5 studies (maximum)"}`. Success returns `{"studies": [...]}` with status **201**. (`backend/routes/merge_routes.py :: add_study_to_merge_workspace`)

**Every merge route below that resolves artifacts** — `validate_merge_workspace`, `get_workspace_samples`, `get_workspace_study_samples`, `submit_merge_job` — gets them from `helpers/merge_helpers.py :: _get_artifacts`, which returns only the **public artifacts of a public study** (`[]` for a study that is no longer public), minus any artifact whose files may hold human reads and are locked for this viewer (`helpers/artifact_access.py :: locked_artifact_ids`). A chosen artifact that isn't public, or is locked, is therefore treated as absent.

### remove_study_from_merge_workspace

`DELETE /api/merge-workspaces/<workspace_id>/studies/<int:study_id>` — session + CSRF. Returns `{"studies": [...]}` with the remaining slots, or **404** when the store returns the sentinel `"not_found"`. (`backend/routes/merge_routes.py :: remove_study_from_merge_workspace`)

### update_merge_workspace_study

`PATCH /api/merge-workspaces/<workspace_id>/studies/<int:study_id>` — session + CSRF.

Body accepts `chosen_artifact_ids` (list) or the legacy singular `chosen_artifact_id`, plus an optional `sample_filter`. The handler normalizes either form to a list before storing. Returns `{"studies": [...]}`, or **404** on the `"not_found"` sentinel. (`backend/routes/merge_routes.py :: update_merge_workspace_study`)

### validate_merge_workspace

`GET /api/merge-workspaces/<workspace_id>/validate` — session.

Pre-flight check the merge UI calls before enabling submit. No request body. **404** for an unknown workspace.

The first gate is a study-level data-type intersection via `studies_type_intersection`. With more than one study and no shared type, it short-circuits and returns a fully-formed but negative result — `compatible: false`, an explanatory string in `errors`, and an **empty** `studies` array. Clients must not assume `studies` is populated whenever the workspace has slots.

Otherwise, per slot:

1. `_resolve_artifact(slot, artifacts, common_type)` picks the explicitly chosen artifact or autopicks one within the common type.
2. True sample membership comes from `get_biom_sample_ids` reading the BIOM file (cached indefinitely). On any exception it degrades to `_get_sample_ids(sid)`, the study-level sample list — which is a **superset** of what the BIOM actually contains, so a read failure silently inflates the overlap preview.
3. The resolved artifact is copied and annotated with `num_samples` and a human-readable `reason` from `autopick_reason`.
4. An explicit `sample_filter` on the slot overrides BIOM membership; a malformed filter falls back to it.

Namespace compatibility runs with `explicit_only=True`. A merge preview (`compute_merge_preview`) is computed only when at least two studies resolved non-empty sample sets, and is `null` otherwise.

```json
{
  "compatible": true, "namespace_groups": {}, "warnings": [], "errors": [],
  "studies": [ { "study_id": 10317, "auto_artifact": {}, "chosen_artifact_ids": [] } ],
  "preview": null
}
```

Note that `validate` and `submit_merge_job` do **not** run the same check: validate passes `explicit_only=True`, submit does not. A workspace can validate clean and still be rejected at submit.

`backend/routes/merge_routes.py :: validate_merge_workspace`

### get_workspace_samples

`GET /api/merge-workspaces/<workspace_id>/samples` — session. Returns a skeleton for the sample browser: `{"studies": [{"study_id", "study_title", "total"}]}`, where `total` is the BIOM sample count. **404** for an unknown workspace. A BIOM read failure leaves `total` at `0` rather than erroring. (`backend/routes/merge_routes.py :: get_workspace_samples`)

### get_workspace_study_samples

`GET /api/merge-workspaces/<workspace_id>/studies/<int:study_id>/samples?offset=0&limit=100` — session.

Paged samples with metadata for one study, via `build_sample_page`. `offset` floors at 0; `limit` is clamped to 1–500 (default 100); non-numeric values → **400** `{"error": "Invalid offset or limit"}`. **404** for an unknown workspace, a study not in the workspace, or a study with no resolvable BIOM artifact path. (`backend/routes/merge_routes.py :: get_workspace_study_samples`)

### submit_merge_job

`POST /api/merge-workspaces/<workspace_id>/jobs` — session + CSRF.

Validates the whole workspace, snapshots it, creates a job row, and hands execution to the background executor. Returns **202**, never 200.

No meaningful request body — the job is built entirely from stored workspace state. Rejections, all **400** unless noted:

| Condition | Response |
|---|---|
| Unknown/unowned workspace | **404** `{"error": "Not found"}` |
| No studies in workspace | `{"error": "No studies in workspace"}` |
| No common data type across >1 study | `{"error": "Studies share no data type in common.", "errors": [...]}` |
| A study resolves to no BIOM artifact | `{"error": "Study <id> has no BIOM artifact"}` |
| A chosen artifact has no `full_path` | `{"error": "Study <id> artifact <aid> has no file path"}` |
| Namespace check fails | `{"error": "Workspace validation failed", "errors": [...]}` |

Artifact resolution per slot: explicit `chosen_artifact_ids` are looked up against the study's artifacts; if none of them match, it falls back to `autopick_artifact` over the type-filtered set rather than failing. Unlike `validate`, a slot may contribute **multiple** artifacts to the snapshot, but only `chosen_arts[0]` is used for the namespace compatibility check.

The snapshot written to the job is a flat list of one entry per artifact:

```json
[ { "study_id": 10317, "artifact_id": 4521,
    "artifact_path": "/path/to/otu_table.biom", "sample_ids": null } ]
```

`sample_ids` here is the raw parsed `sample_filter` — `null` when the slot had no filter — not the resolved sample list used for validation. The executor therefore re-resolves membership itself.

`create_merge_job` writes the row with status `pending`, then `run_merge_job` is submitted to `_bg_executor` with a status callback that writes back `status`, `error_message`, and `result_path`. The response is the freshly created job, before any execution:

```json
{ "job_id": "uuid", "workspace_id": "abc123", "user_id": "...",
  "status": "pending", "created_at": "...", "updated_at": "..." }
```

Poll `poll_merge_job` for progress. Merge execution runs a local `conda run` and is dev-only — see TKT-015 and `07-merge-and-biom.md`.

`backend/routes/merge_routes.py :: submit_merge_job`

### get_workspace_jobs

`GET /api/merge-workspaces/<workspace_id>/jobs` — session. Returns a JSON **array** of jobs for this workspace and user, newest first. No 404 — an unknown workspace returns `[]`. (`backend/routes/merge_routes.py :: get_workspace_jobs`)

### poll_merge_job

`GET /api/merge-jobs/<job_id>` — session. Returns the job row including `status`, `error_message`, and `result_path`. **404** if the job does not exist or belongs to another user — `get_merge_job` is owner-scoped by design so polling cannot leak another user's job. (`backend/routes/merge_routes.py :: poll_merge_job`)

---

## Artifacts

**Visibility rule (TKT-043, 2026-10-12).** Every signed-in Qiita user reaches these routes, and QiitaExplore does not resolve per-user Qiita permissions, so they serve only **public artifacts of public studies**. Visibility is per artifact: a public study can hold private, sandboxed or archived artifacts. `helpers/qiita_fetch.py :: public_artifact_ids(study_id)` reads the public artifact ids live (empty for a non-public study, or when the read fails). `helpers/merge_helpers.py :: public_artifacts(study_id)` returns the artifact-graph nodes for those ids (a node whose files are locked for this viewer comes back without them, marked `files_locked`), and `_get_artifacts` filters the prep-joined artifact list to those ids, dropping the locked artifacts entirely. The sequence-file query behind `download_fastq_manifest` and the Sample Aggregation export (`helpers/fastq_manifest.py :: _FILES_FROM`) joins only public artifacts.

### get_artifact_samples

`GET /api/artifacts/<int:artifact_id>/samples?study_id=<id>&limit=50` — session.

Reads sample IDs from the BIOM file, then joins metadata from `qiita.sample_{study_id}` for the first `limit` of them. `limit` is capped at 500. Missing `study_id` → **400**; artifact not found among the study's public artifacts (or the study isn't public), or lacking a file path → **404**; a BIOM read failure → **500** with the exception text. Returns a JSON **array** of `{"sample_id": "...", "fields": {...}}`, with `fields` empty for samples that have no metadata row. (`backend/routes/artifact_routes.py :: get_artifact_samples`)

### get_artifact_sample_counts

`POST /api/artifacts/sample-counts` — session + CSRF.

Body `{"study_id": 10317, "artifact_ids": [1, 2]}`; either missing or empty → **400**. Returns a bare map `{"<artifact_id>": <count>}`. Artifacts that are unknown, not public, lack a file path, or fail to read are **omitted** rather than reported — a short response is the only signal that something failed. (`backend/routes/artifact_routes.py :: get_artifact_sample_counts`)

### download_artifact_file

`GET /api/artifacts/<int:artifact_id>/files/<int:filepath_id>/download?study_id=<id>` — session.

Streams one file from an artifact as an attachment. Missing `study_id` → **400**. `_resolve_artifact_file` looks the artifact up in `public_artifacts(study_id)` — so a private study, or a private artifact in a public study, fails with `Artifact <id> not found or not public in study <id>`. A public artifact that may hold human reads fails with `This artifact may contain human reads; …` unless the viewer is the study's owner, a shared user or a Qiita admin. A raw artifact of a study with `public_raw_download` off fails with `Raw data of this study can only be downloaded from Qiita` for anyone else, too (`helpers/artifact_access.py`; docs/02-authentication.md). It then finds the matching `filepath_id`, resolves the real path, and checks it is a file not under `_FORBIDDEN_ROOTS` (`/etc/`, `/proc/`, `/sys/`, `/dev/`, `/root/`).

Every failure mode raises `ValueError` and is returned as **403** — including "File not found on disk", which is a 404 condition reported as a permissions error. See the closing findings. (`backend/routes/artifact_routes.py :: download_artifact_file`)

### download_fastq_manifest

`GET /api/artifacts/<int:artifact_id>/fastq-manifest?study_id=<id>` — session.

Returns a QIIME 2 V2 manifest (TSV attachment, `manifest_prep<prep>_artifact<id>.tsv`) mapping each sample to its FASTQ path(s) under `QIITA_BASE_DATA_DIR`. Missing `study_id` → **400**; a study that isn't public → **404** `{"error": "Study not found or not public"}`; an artifact that isn't a public `per_sample_FASTQ` artifact of the study → **404**. The file query (`helpers/fastq_manifest.py`) only joins **public** artifacts, so a non-public artifact gets the same 404. An artifact that may hold human reads → **403** for anyone but the study's owner, shared users and Qiita admins. (`backend/routes/artifact_routes.py :: download_fastq_manifest`)

### download_merge_result

`GET /api/merge-jobs/<job_id>/download` — session.

Sends the merge result tarball as `merge_<job_id>.tar.gz` with mimetype `application/gzip`. **404** if the job is unknown or owned by another user; **400** `{"error": "Job is <status>, not done"}` if incomplete; **404** `{"error": "Result file not found"}` if the recorded `result_path` is absent from disk. (`backend/routes/artifact_routes.py :: download_merge_result`)

---

## Aggregations

A Sample Aggregation is a user-owned, named set of **file rows** grouped by study (`backend/store/aggregation_crud.py`; tables `aggregations`, `aggregation_studies`, `aggregation_files` — see appendix B). A row is a `(sample_id, artifact_id)` pair: the sample's file in one artifact, and since every artifact belongs to exactly one prep (`qiita.preparation_artifact`; checked on AGP, 5,969 of 5,969 artifacts) a row also fixes its **prep** (`helpers/study_samples.artifact_preps`). Adding a study checks every one of its rows; the tab then unchecks or re-checks individual rows, so one sample's two artifacts can be exported separately. A sample with no file under the study's filter is a placeholder row that can't be checked. (Before 2026-09-30 selection was per sample in `aggregation_samples`; such a study is migrated lazily on first use — `aggregation_crud.migrate_study_rows`.) Every mutation returns the full aggregation, and the frontend patches its state from that body rather than re-fetching:

```json
{ "aggregation_id": "…", "user_id": "…", "name": "…", "created_at": "…", "updated_at": "…",
  "studies": [{ "study_id": 232, "study_title": "…", "study_abstract": "…", "data_types": "16S",
                "num_samples": 115, "num_preps": 1, "fastq_artifact_count": 1,
                "pi_name": "…", "pi_affiliation": "…", "year": 2015, "is_gold": 1,
                "selected_rows": 113, "file_rows": 115, "rows_v": 1, "added_at": "…",
                "file_filter": { "data_types": ["Metagenomic"], "processing": [], "artifacts": [] } }] }
```

`num_samples` is the number of sample rows of the study when it was added (the `qiita_sample_column_names` sentinel excluded); `fastq_artifact_count` counts its `per_sample_FASTQ` + `FASTA` artifacts at add time; `file_rows` is how many `(sample, artifact)` rows it had then (the badge's denominator; `null` for a study not yet migrated); `selected_rows` is live (for an unmigrated study it is still the count of checked samples).

Each study's `file_filter` is its own saved choice of **data types** (e.g. `Metagenomic`, `16S`), **artifact ids** (as strings) and **processing steps** — the Qiita command that produced each per-sample artifact, e.g. `Atropos v1.1.24`, `Adapter and host filtering v2023.12`, or `Raw upload` for uploads (`qiita.software_command.name` via `artifact.command_id`). An empty list means any. Processing exists because one metagenomic prep often holds the same reads two or three times (raw, adapter-trimmed, host-filtered): measured on AGP (10317), 96 of 191 metagenomic preps have 2–3 `per_sample_FASTQ` artifacts, so an unfiltered export carries ~8 files per sample. Data type covers a broader case too: a study can have samples with **no per-sample sequence file at all** — e.g. a 16S study whose only artifacts are `Demultiplexed`/`BIOM` (measured: studies 101, 1070, 1889) — and those samples still belong to a data type via **prep membership** (`qiita.prep_template_sample`, `helpers/study_samples.prep_data_types`), same as the Browse card's chips.

The filter is **per study** (since 2026-09-30): each study's sample-table toolbar lists that study's own options and edits that study's filter, which narrows only that study's table and its rows in the export. It used to live on the aggregation, so one study's toolbar offered every study's artifacts, and an artifact pick (artifacts belong to exactly one Qiita study) emptied every other study's table and export. On upgrade, an aggregation-level filter was copied to each of its studies without its artifact picks (`store/db.py :: _move_aggregation_filters_to_studies`).

Within a study the filter has two effects:
1. **Scope** — which samples are in the sample table at all. A sample stays listed if no data type is chosen, or its prep membership **or** file data types intersect the chosen set (`helpers/sample_files.in_scope`). A chosen artifact is stricter: the sample must have a file in one of the chosen artifacts. Processing never narrows scope.
2. **File counting** — `fastq`/`fasta`, files-first order, `show`, `with_files`, `select: "with_files"`, `file-facets`'s counts, and the export all use the **full** filter (data type, processing **and** artifact). Matching is per artifact (`helpers/fastq_manifest.group_matches`), and `run_prefix` claiming is per artifact too, so filtering never changes which file a kept sample resolves to.

A sample in scope only by prep membership (no matching file) shows `fastq: null`, `fasta: false` — "—" in the UI — rather than being hidden.

### api_list_aggregations / api_create_aggregation / api_update_aggregation / api_delete_aggregation

`GET /api/aggregations` → `{"aggregations": [...]}`. `POST /api/aggregations` `{"name"}` (blank → "Untitled") → **201**. `PATCH /api/aggregations/<id>` `{"name"}` → the aggregation; **400** on a blank name, or if the body carries `file_filter` (the filter is saved per study — see below); **404** unknown/unowned. `DELETE /api/aggregations/<id>` → `{"deleted": id}`; the study and row records cascade.

### api_set_study_file_filter

`PATCH /api/aggregations/<aggregation_id>/studies/<int:study_id>` — body `{"file_filter": {"data_types": [...], "processing": [...], "artifacts": [...]}}`, that study's whole filter (omitted keys and empty lists mean any). Returns the full aggregation (`store/aggregation_crud.py :: set_study_file_filter`). **400** when `file_filter` is missing or malformed (unknown key, a non-list, an empty or >200-char string, or more than 50 items in `data_types` or `processing` — `artifacts` allows up to 5,000, since a chat aggregation can store a data type's whole artifact set; duplicates are dropped and lists sorted); **404** when the aggregation is unknown/unowned or the study is not in it. Re-adding a study keeps its filter.

### api_aggregation_file_facets

`GET /api/aggregations/<aggregation_id>/file-facets` — `{"exportable", "selected"}` for the tab header: `selected` is every checked row, `exportable` the checked rows that pass **their own study's** filter. With `?study_id=<id>` (**404** if the study is not in the aggregation) the response also carries that study's picker options, under its own filter:

```json
{ "exportable": 7306, "selected": 41601,
  "data_types": [{ "name": "16S", "count": 118 }, { "name": "Full Length Operon", "count": 73 },
                  { "name": "Metagenomic", "count": 7306 }],
  "processing": [{ "name": "Adapter and host filtering v2023.12", "count": 3771 }, { "name": "Raw upload", "count": 7379 }],
  "artifacts": [{ "name": "43738", "count": 210 }, { "name": "90914", "count": 210 }] }
```

`facet_counts(file_maps, prep_maps, file_filter)` (`helpers/sample_files.py`) computes the lists for that one study, facet-style so picking one option doesn't hide the others:
- **Data type** counts are distinct samples **in scope** for that type (prep membership ∪ file, same as `in_scope` above) — `16S` above comes entirely from prep membership, since studies 101/1070 have no per-sample file. These counts **ignore the processing filter**, since scope doesn't depend on it.
- **Processing** counts are distinct samples with a matching **file**, narrowed by the data-type filter (unaffected by data types that have no file, since processing describes files).
- **Artifact** counts are distinct samples with a file in that artifact under the data-type and processing picks; only this study's artifacts are listed, ordered numerically.

A selected name with nothing left is still listed, at count 0, so it can be unticked. `exportable` is the number of **checked** rows under the full saved filter — `0` means both exports would 404, and the tab disables them; it can be lower than a data type's scope count when that type has no file (e.g. picking `16S` alone against studies 101/1070 gives `exportable: 0`). Computes each study's availability map (`get_sample_files`, cached 6 h) and prep-membership map (`prep_data_types`, memoized 1 h) — the first call on a cold 50-study aggregation can take tens of seconds.

### api_add_study_to_aggregation

`POST /api/aggregations/<aggregation_id>/studies` — body `{"study": {study_id, study_title, study_abstract, data_types, num_samples, num_preps, pi_name, pi_affiliation, year, is_gold}}`: the Browse card's header, snapshotted so the tab renders the same card. Only `study_id` is validated. **403** if the study is not public, **404** unknown/unowned aggregation, **400** over the 50-study cap. Resolves the study's availability map (`helpers/sample_files.get_sample_files`) and stores one checked row per `(sample, artifact)` in it, snapshotting `file_rows`. Re-adding a study already present is a no-op — it does **not** re-check rows the user unchecked. Artifacts that appear in Qiita later are not auto-checked (use *Select all*). An optional `file_filter` (`{data_types, processing, artifacts}`, validated like the PATCH; **400** when malformed) checks only the rows it keeps and is saved as the study's filter in the same insert. The chat's aggregation card sends it.

### api_remove_study_from_aggregation

`DELETE /api/aggregations/<aggregation_id>/studies/<int:study_id>` → the aggregation; the study's `aggregation_files` rows go with it (FK cascade).

### api_aggregation_study_samples

`GET /api/aggregations/<aggregation_id>/studies/<int:study_id>/samples?offset=0&limit=200&q=&show=all&group=&sort=&dir=` — `limit` 1–500 **rows** (a page is one SQLite `IN (…)` bind list, kept under the 999-variable ceiling), `q` = case-insensitive substring over the sample id or any metadata value (`sample_values::text ILIKE`), `show` = `all` | `with_files` | `without_files`, `group` = `prep`, `sort` = `prep` | `artifact` with `dir` = `asc` | `desc` (**400** for anything else). Response:

```json
{ "study_id": 232, "total": 115, "offset": 0, "limit": 200, "with_files": 88,
  "columns": ["sample_type", "host_body_site", "env_material", "empo_3"], "selected_count": 113,
  "rows": [{ "sample_id": "232.…", "artifact_id": 2247, "prep_id": 1134, "selected": true,
             "fastq": "paired", "fasta": false, "prep_ids": [1134],
             "data_types": ["16S"], "file_data_types": ["16S"], "processing": ["Raw upload"],
             "file": { "r1": "/qmounts/…_R1.fastq.gz", "r2": "/qmounts/…_R2.fastq.gz", "barcodes": "" },
             "fields": { "sample_type": "…", "…": "…" } }],
  "groups": [{ "prep_id": 1134, "data_type": "16S", "count": 2 }] }   // only with ?group=prep
```

Two narrowing passes, both driven by the study's saved `file_filter`. First **scope**: `ids` is filtered to `helpers.sample_files.in_scope(prep_types, entries, file_filter)` — a sample stays if no data type is chosen, or its prep membership (`helpers.study_samples.prep_data_types`) or file data types intersect it; processing plays no part here. Then **file availability**: `helpers.sample_files.get_sample_files` narrowed by the **full** filter via `effective()` → `{sample_id: (fastq, fasta)}` (the map itself is per data type × processing step, see appendix B `study_sample_files_cache`); `show` filters the in-scope list by this, and it is then stably re-sorted files-first (samples with a file first, original id order preserved within each group) before the `offset`/`limit` slice — a plain SQL `LIMIT`/`OFFSET` over `qiita.sample_<id>` cannot express availability-first ordering.

**Rows.** A row is one `(sample, artifact)` pair under the study's filter (`helpers/aggregation_rows.order_rows`); `prep_id` is its artifact's prep (`artifact_preps`). A sample with no file under the filter is one placeholder row (`artifact_id: null`, `file: null`, `selected: false`, never checkable; `prep_ids` lists its member preps). `selected` is per row. `total`, `offset`/`limit` and `with_files` count rows. `sort` orders rows by `prep_id` or `artifact_id` (rows with none last either way; ties keep files-first / id order). `group=prep` clusters rows under their prep, ascending (a placeholder goes under each member prep that passes the Data type filter, else `prep_id: null` = "No prep"), `groups` carries each group's header data, `sort=prep` orders the groups and `sort=artifact` the rows inside them.

Paging happens in **Python**, not SQL, for the same reason. `with_files` is the count of file rows (in-scope samples) **within the `q`-filtered set, before `show` narrows it** — it is the fixed "N" for the tab's "With files (N)" toggle regardless of which `show` value is currently selected. Per row, `fastq`/`fasta` are under the full filter. The type and step fields describe the row, not the whole sample (`backend/routes/aggregation_routes.py :: api_aggregation_study_samples`): a file row has `data_types` and `file_data_types` both `[<its artifact's data type>]` and `processing: [<its artifact's step>]`; a placeholder row has `data_types` = the sample's prep-membership types, `file_data_types: []` and `processing: []` — "this sample is in a prep of that type, but has no per-sample sequence file under the filter" (e.g. a 16S study with only `Demultiplexed`/`BIOM` artifacts). `columns` are up to four display columns picked from the study's own metadata column list (`helpers/study_samples.display_columns`, memoized per worker for an hour); the full field set of one sample is `GET /api/studies/<sid>/samples/<sample_id>`. **404** if the study is not in the aggregation; **400** on a non-integer offset/limit.

### api_set_aggregation_rows

`PATCH /api/aggregations/<aggregation_id>/studies/<int:study_id>/samples` — body either `{"add": [{"sample_id", "artifact_id"}, ...], "remove": [...]}` (≤ 50,000 rows each; `artifact_id` an integer) or `{"select": "all" | "none" | "with_files" | "matching", "q": "..."}`. `"all"` (every row of the study, filter-independent) / `"none"` / `"with_files"` (the rows under the study's saved `file_filter` — exactly what the export can contain, optionally narrowed by `q`) **replace** the whole selection; `"matching"` (requires `q`) **adds** every row of the samples the text filter hits to whatever is already checked. Returns the full aggregation; **400** on any other body. Rows are stored as given — a bogus pair is counted but never resolves to a file in the export. A study still on legacy per-sample selection is migrated first.

### download_aggregation_export

`GET /api/aggregations/<aggregation_id>/export.<ext>` with `ext` = `csv` | `tsv` | `xlsx` (any other → **404**), `Content-Disposition: attachment; filename=aggregation_<id>_samples.<ext>`. One table, header `study_id,sample_id,artifact_id,data_type,processing,R1,R2,barcodes` (`helpers/fastq_manifest.EXPORT_HEADER`): one row per **checked** `(sample, artifact)` row, each study restricted to its own saved `file_filter` (`fetch_export_rows(selected, {study_id: filter})`). R1 is the forward read, or a `FASTA` artifact's `raw_fasta`; R2 and barcodes are blank when absent. A sample in two preps, or in two processing copies of one prep, gets a row for each; a pooled (multiplexed) run repeats the same paths for every sample of its prep. Files are matched to samples by `run_prefix` over the prep's **full** sample list and only then filtered to the checked `(sample_id, artifact_id)` set (`helpers/fastq_manifest.build_export_rows` — longest-prefix-first claiming needs every sample present). Samples with no resolvable file are omitted. **400** `No rows selected`; **404** when the studies have no sequence artifact matching their filters, or no checked sample resolves.

`csv` is for scripts and pandas, and `tsv` is the same rows tab-separated. `xlsx` (`to_xlsx`, openpyxl write-only, bold frozen header) writes every column but `study_id` as a **text** cell with number format `@`. That is the fix for "the sample id shows the study id": opened in Excel or Numbers, the CSV's `10317.000001062` parses as a number and displays as `10317`, identical to `study_id`. It replaced an earlier `?spreadsheet=1` CSV that wrote `="…"` formulas, which only read as text in apps that evaluate CSV formulas.

Plain links from the tab either way: the session cookie rides along on top-level navigation and GET carries no CSRF.

`backend/routes/aggregation_routes.py`

## Notes and observations

Behaviors that are easy to misread from the route names alone:

- **Silent-success mutations.** `api_delete_project`, `api_delete_chat`, `api_delete_global_chat`, and `patch_merge_workspace` return success regardless of whether anything was affected. Clients cannot distinguish "deleted" from "never existed".
- **Empty-list-instead-of-404.** `get_workspace_jobs` returns an empty collection for an unknown parent.
- **One Anthropic key for everyone.** `api_get_settings` reports a single server-wide key; since 2026-10-12 there is no route that writes it (TKT-042). Per-user keys are TKT-102.
- **Artifact routes are public-only, not owner-scoped.** Since 2026-10-12 they serve only public artifacts of public studies (TKT-043); artifacts are not owned by QiitaExplore users, so there is no ownership check. The download's path safety is still a blocklist of forbidden roots rather than an allowlist of permitted ones.
- **Validate and submit disagree.** `validate_merge_workspace` runs `check_namespace_compatibility(..., explicit_only=True)`; `submit_merge_job` runs it without that flag. A green validate does not guarantee a successful submit.
- **`str(e)` leaks into responses.** `api_study_detail`, `search`, `api_search_facets`, `api_first_studies`, `api_sample_detail`, and `get_artifact_samples` return raw exception text in 500 bodies.

---

## See also

- [`02-authentication.md`](02-authentication.md) — both logins (classic Qiita and qiita-miint) and one account per email, brute-force limits, the session model and Qiita re-check, the CSRF contract, and the public-only data rule
- [`06-streaming-and-chat.md`](06-streaming-and-chat.md) — SSE contract and the frontend segments model
- [`07-merge-and-biom.md`](07-merge-and-biom.md) — merge workspace lifecycle, BIOM resolution, and job execution
- [`appendix-c-agent-tools-and-sse.md`](appendix-c-agent-tools-and-sse.md) — agent tool definitions and full SSE event payloads
