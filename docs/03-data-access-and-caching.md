# 03 — Data Access and Caching

*Where study data comes from, why the same fact is stored in three places, and how a conversation's context is budgeted when it does not fit.*

Prerequisites: [`01-architecture.md`](01-architecture.md) — in particular the per-worker isolation model and the three PostgreSQL access mechanisms.

---

## `qiita_fetch` is the read surface

Much of the reading of classic Qiita's PostgreSQL database goes through one module: `backend/helpers/qiita_fetch.py`. It owns study headers, sample metadata, prep metadata, artifact/filepath resolution, and the formatting of all of it into the compact text blocks that reach the LLM.

That consolidation is worth preserving, for a reason beyond tidiness. The roadmap's largest item is replacing direct PostgreSQL access with calls to the Qiita-MIINT platform. `qiita_fetch` is the chokepoint where that swap happens: reimplement its functions against REST and Arrow Flight, and most of the application does not notice. Every read that bypasses it is a second place that migration will have to touch. See [`11-roadmap.md`](11-roadmap.md).

The bypasses that exist today are not few:
- `sample_search`, with its own per-call pools and timeout, and the one remaining `TRN` call site (see below).
- `artifact_graph`, which borrows one shared-pool connection.
- Seven modules that call `helpers/pg_pool.py :: pooled_fetchall` directly:
  - `services/study_service.py`, `services/relevance.py` and `services/browse_filters.py`;
  - `helpers/study_samples.py`, `helpers/study_tools.py`, `helpers/artifact_access.py` and `helpers/fastq_manifest.py`.
- `helpers/qiita_accounts.py` (classic sign-in), which keeps its own pool.

### The failure posture

`qiita_fetch :: _qiita_fetch` swallows exceptions and returns a caller-supplied default. `artifact_graph :: fetch_artifact_graph` logs and returns `None` rather than raising, and `study_detail._load` shows that as an empty graph without caching it. This is consistent across the data layer, and it is a deliberate choice: **a Qiita read failure degrades the response rather than failing the request.** A study card renders without its data types; a chat answers without prep detail.

The cost is that a persistent upstream problem is invisible from the UI — it looks like missing data, not like an error. Diagnosis goes through the logs. This tension is tracked as TKT-002.

---



## Connection management



### The shared pool

`backend/helpers/pg_pool.py :: get_pool` builds a `ThreadedConnectionPool(PG_POOL_MIN_CONN, PG_POOL_MAX_CONN)` — default 1 to 8 — behind double-checked locking, on first use. Its connections set `connect_timeout=5` and TCP keepalives, so a silent PostgreSQL fails a connect fast instead of pinning a request thread. They set no `statement_timeout` (TKT-103).

**The laziness is the point.** Gunicorn imports the application and *then* forks its workers. A pool built at import time would exist in the parent, and every child would inherit duplicate file descriptors pointing at the same PostgreSQL sockets — two processes reading one connection's response stream. Deferring construction to first use guarantees each worker opens its own.

`pooled_fetchall(sql, params)` runs in autocommit and returns the connection in a `finally` block. It is the default read path.

Remember from [`01-architecture.md`](01-architecture.md) that the pool is **per worker**: `PG_POOL_MAX_CONN=8` across 4 workers is a ceiling of 32 connections, not 8.

### The one remaining `TRN` call site

`TRN` is Qiita's own transaction singleton — one process-wide psycopg2 connection. Under `gthread` workers it is **not thread-safe**, and the failure mode is silent: two threads interleaving statements on one connection, with one request receiving another's rows.

One live call site remains: `backend/helpers/sample_search.py :: _get_candidate_ids`, the candidate-study lookup. The single-sample metadata fetch in `routes/study_routes.py` now goes through `helpers/study_samples.py :: fetch_sample_fields`, which uses the shared pool.

Every other mention of `TRN` in the backend is that file's import or a docstring explaining why a module avoids it. Removing this one is the real scope of TKT-007.

### Per-call pools

`sample_search` constructs a **fresh pool per call**, with up to 16 connections. Each connection gets `options="-c statement_timeout=15000"` in its connection string (`SAMPLE_SEARCH_PROBE_TIMEOUT_MS`), and the pool is closed in a `finally`. Two things make this necessary rather than wasteful:
- A per-statement timeout cannot be attached to a borrowed shared connection.
- Borrowing 16 connections at once from a pool sized 1–8 would fail. psycopg2's `ThreadedConnectionPool.getconn` raises `PoolError` when the pool is exhausted; it does not wait.

Full detail in [`04-search.md`](04-search.md).

`artifact_graph` borrows one shared-pool connection for its five queries.

---



## Cache layers

The same study header can exist in three places at once, with three different lifetimes. Each layer solves a problem the others cannot. Several smaller caches, listed after Layer 3, hold narrower facts.


| Layer                  | Where                       | Scope               | TTL                  | Invalidation                 | Survives restart? |
| ---------------------- | --------------------------- | ------------------- | -------------------- | ---------------------------- | ----------------- |
| **1. Header memo**     | `_study_header_cache` dict  | One gunicorn worker | 3600 s               | Time only                    | No                |
| **2. Study detail**    | SQLite `study_detail_cache` | All workers         | 6 h (hardcoded)      | Time, plus a staleness probe | Yes               |
| **3. BIOM sample IDs** | SQLite `biom_sample_cache`  | All workers         | **None — permanent** | Never                        | Yes               |




### Layer 1 — the in-process memo

`qiita_fetch :: _fetch_study_header_cached` memoises study headers in a module-level dict with a one-hour TTL. Its callers are pinning (`_pin_studies_validated`), study reports (`_build_samples_report_payload`), pinned context (`helpers/pinned_context.py`), and the study and workspace tools (`study_tools.py :: check_study`, `workspace_tools.py`). These paths ask for the same header repeatedly, and a dictionary lookup is free. Search does not use the memo: it reads headers in batch (`search_studies_with_sql`, `_fetch_study_headers`).

Its limits follow directly from being per-worker (see [`01-architecture.md`](01-architecture.md)): a header memoised on worker 2 is cold on the other three, so the **effective miss rate across a 4-worker deployment is roughly 4×** what a single-process reading would suggest. It is also unbounded — nothing evicts entries before their TTL, and a worker serving many distinct studies grows it monotonically. At the current scale this is not a problem; it would become one under a workload that touched tens of thousands of studies per worker lifetime.

> **Known limitation — a miss is memoised too (TKT-109).** When no header comes back, the memo stores `None` for the full hour. A transient PostgreSQL error produces that `None` as well, because `_qiita_fetch` turns the error into an empty result. One failed read therefore has these effects for up to an hour on that worker:
> - Pins and study reports treat a public study as private or not found.
> - The study and workspace tools lose its title and counts.

### Layer 2 — `study_detail_cache`

The heavy layer. One row per study, holding preps, artifacts, the artifact graph, prep metadata, sample lists, a sample-context text block, and a total sample count. Six-hour TTL, hardcoded as `_STUDY_DETAIL_CACHE_TTL_HOURS` in `backend/store/cache.py` — it is **not** environment-tunable.

Beyond the TTL there is a **staleness probe** in `backend/helpers/study_detail.py :: _load`. It re-fetches the artifact graph in any of these cases:
- the cached graph is empty;
- its first artifact node lacks `filepaths`, `visibility` or `paths_v`;
- its first job node lacks `command_params`.

This catches rows written by an older version of the code whose shape has since gained fields, without requiring a cache-wide invalidation or a migration.

> **Known defect — the TTL check fails open.** `backend/store/cache.py :: _fresh` returns "fresh" when `cached_at` is missing or unparseable. Such a row is a **cache hit** however old it is, not a miss. `_fresh` also guards `study_sample_files_cache` and `study_human_reads_cache`. Compare `backend/store/auth_store.py :: get_session_by_token`, which fails *closed* on a malformed timestamp. The auth path gets this right; the cache path does not. Low impact today, but it is the wrong default.



### Layer 3 — `biom_sample_cache`

Sample IDs read out of a BIOM file, cached **forever**, with no TTL and no invalidation path.

This is correct, and worth understanding rather than treating as an oversight: **Qiita artifacts are immutable.** An artifact is the output of a processing job; reprocessing produces a *new* artifact with a new id. The sample IDs inside artifact 4821 cannot change, so a cache keyed on `artifact_id` can never go stale. Reading them is expensive (opening an HDF5 file), so caching permanently is strictly better than any TTL.

`backend/helpers/biom_samples.py :: read_biom_sample_ids` reads `f["sample/ids"]` directly via h5py, falling back to a full `biom.load_table` only if that fails — the direct read avoids parsing the entire count matrix to get a list of names.

### Smaller caches

| Cache | Where | Scope | TTL |
| --- | --- | --- | --- |
| Per-sample file availability | SQLite `study_sample_files_cache`, filled by `helpers/sample_files.py` | All workers | 6 h, its own `cached_at` |
| Which artifacts may hold human reads | SQLite `study_human_reads_cache`, filled by `helpers/artifact_access.py` | All workers | 6 h, its own `cached_at` |
| File-availability memo in front of that table | `helpers/sample_files.py :: _memo` | One worker | 600 s |
| Sample columns, per-sample prep data types, artifact → prep | `helpers/study_samples.py` (`_columns_cache`, `_prep_dt_cache`, `_artifact_prep_cache`) | One worker | 1 h |
| Every public study's title and alias, for `resolve_study` | `helpers/study_tools.py :: _titles_cache` | One worker | 1 h |
| Browse facet lists | `services/browse_filters.py :: _facets_cache` | One worker | 6 h |

---



## The COALESCE upsert pattern

This is the most reusable idea in the store layer, and it explains a shape you will see repeatedly.

The problem: `study_detail_cache` has nine payload columns, filled by **different callers at different times**. The study-detail route writes preps and artifacts. Project enrichment and chat context building write `samples_context`. Study reports, pinned context and the workspace preload (`POST /api/projects/<id>/preload`) write `full_samples_json`, through `qiita_fetch :: _get_or_fetch_full_samples`. A naive `INSERT ... ON CONFLICT DO UPDATE SET col = excluded.col` would have each caller null out the columns it does not know about.

The fix is to COALESCE every field against its existing value:

```sql
INSERT INTO study_detail_cache(study_id, preps_json, samples_context, cached_at)
VALUES(?, ?, ?, ?)
ON CONFLICT(study_id) DO UPDATE SET
    preps_json      = COALESCE(excluded.preps_json,      study_detail_cache.preps_json),
    samples_context = COALESCE(excluded.samples_context, study_detail_cache.samples_context),
    cached_at       = excluded.cached_at
```

Now **passing** `None` **preserves whatever is already stored.** Any caller can write the one or two columns it computed, in any order, without coordinating with the others and without a read-modify-write cycle. `backend/store/cache.py :: upsert_study_detail_cache` applies this to every payload column.

> **The pattern has a limit, and this row hits it.** `cached_at` is assigned **unconditionally** while the payload columns COALESCE. So writing one fresh column resets the six-hour clock for **all nine**. A row can therefore read as a valid cache hit while some of its payload is arbitrarily older than the TTL nominally permits — for example, a `samples_context` refresh silently extends the life of preps and artifacts fetched five hours earlier. Per-column freshness would require per-column timestamps, which is the real fix if this ever matters. Worth knowing before trusting the TTL as a correctness bound.

---



## Context budgeting

Everything the LLM sees is assembled under a character budget. Three mechanisms bound it.

### The budget itself

`backend/config.py :: context_budget_chars` derives a per-model budget:

```
budget = max(8000, (context_window_tokens - 8000) * 3.5)
```

The 8000-token reserve is a literal, held back for the response and the system prompt. The 3.5 characters-per-token figure is a heuristic, not a measurement — it is deliberately conservative for English prose, and it will be wrong in both directions for text heavy with identifiers or numbers, which sample metadata certainly is.

There are no fixed context constants any more; every budget derives from the selected model's declared window. The configured windows (`config.py :: MODEL_METADATA`) run from 200,000 tokens for the Claude models to 1,048,576 for deepseek-v4-flash. That gives budgets from about 672,000 to about 3.6 million characters, roughly a fivefold spread. The degradation ladder below therefore engages at very different collection sizes depending on the model in use.

### The history window

Web chat turns have no message cap: they replay their stored history and compact it only when it would not fit. `helpers/chat_turn.py :: stream_chat_turn` calls `helpers/chat_history.py :: prepare_history`, which loads every stored turn since the chat's last compaction point, including each turn's tool exchange (`model_transcript`).

When that history is over its budget, older turns are summarized:
- **The budget** is the model's character budget, minus the system prompt and context block, minus a reserve of 16,384 tokens (`HISTORY_COMPACTION_RESERVE_TOKENS`).
- **The newest ~20,000 tokens of whole turns stay verbatim** (`HISTORY_KEEP_VERBATIM_TOKENS`).
- **Older turns are summarized by the chat's own model.** The summary is stored with a new compaction point.

The 10-message cap in `backend/helpers/llm_helpers.py :: _normalize_messages` applies only where no stored turns are passed:
- `stream_agent` without `turn_rows`, which is how `agent_harness.py` and the tests call it;
- the single-shot `llm_chat` / `llm_chat_stream` calls, for example the `/pin` acknowledgement, chat titles and the compaction summarizer itself.

The consequence: a user-supplied constraint from turn one stays verbatim while it is recent. After that, it survives only as well as the summary keeps it. TKT-005 tracks re-validating multi-turn retention.

### The two-tier degradation ladder

`backend/helpers/llm_helpers.py :: _build_project_study_context` assembles a project's studies into context, degrading in two stages as the collection grows, with a plain truncate as the last resort:

```mermaid
flowchart TB
    A["Build full detail block<br/>for every study"] --> B{"fits in budget?"}
    B -->|yes| T1["<b>Tier 1</b> — full detail for all studies"]
    B -->|no| C["In project order, keep each study's<br/>full detail if it still fits in<br/>65% of the detail budget;<br/>the rest → one-line summaries"]
    C --> D{"fits in budget?"}
    D -->|yes| T2["<b>Tier 2</b> — details for some,<br/>summaries for the rest"]
    D -->|no| T3["Hard-clip the Tier 2 candidate<br/>to budget"]
```



What a user loses at each step:

- **Tier 1 → 2.** Studies that don't fit under the 65% mark lose their sample-metadata context, prep detail, and PI information; they keep an ID, a truncated title, and a ~480-character summary. The model can still name them correctly but can no longer reason about their contents. Which studies survive is **order-dependent, not relevance-dependent**. The loop takes studies in the project's order and keeps each full block that still fits (`llm_helpers.py :: _build_project_study_context`). The rule is first-fit, not a prefix: a later, smaller study can keep its detail after an earlier, larger one lost it.

The 65% figure reserves the remaining 35% for the summary lines that the overflow generates — without it, Tier 2 could produce output larger than Tier 1.

A project is capped at `store/crud.py :: PROJECT_STUDIES_CAP` (20 studies), enforced when a study is added (`routes/project_routes.py :: api_add_study`). This is what keeps Tier 2 from needing a further cache-based fallback: there used to be a Tier 3 here — study IDs only (first 60) plus a project summary cached in a `project_context_summaries` table keyed on the project's `updated_at`. That cache was never actually written by anything, so Tier 3 always rendered "No cached summary available." — it was removed along with the table, and replaced by the size cap above.

Pinned studies are budgeted separately by `_build_pinned_reports_context` (`backend/helpers/pinned_context.py`), which gives each inlined study a flat `PINNED_CHARS_PER_STUDY` clamped by the model's window, fetches them across a small thread pool, and — when the caller has tools — inlines only the first `PINNED_INLINE_STUDIES`, listing the rest as manifest lines the model can expand with `get_study_report` or `get_project_study_report` (passed via `report_tool_name`). Callers without tools (`/pin` acknowledgement) inline every pinned study and share the budget across all of them, since a manifest line would name a function they cannot call. Project-scope pin reads join current `project_studies` membership; removing a study from a project purges its pins from every chat in that project.

---



## The local store



### Shape and setup

SQLite, at `QIITA_EXPERIMENT_DB_PATH` (default `backend/data/projects.db`). `backend/store/db.py :: _conn` opens it with `synchronous=NORMAL`, `foreign_keys=ON` and a 30 s busy timeout.

The journal mode depends on the path:
- **`DELETE` under `/ddn_scratch/`.** WAL needs reliable POSIX locking and shared memory. That network filesystem doesn't provide them, and four workers racing on `journal_mode=WAL` failed with "database is locked".
- **`WAL` everywhere else.**

Deployments keep their data under `/ddn_scratch` (`detect_env.sh`, `start_barnacle.sh`), so production and dev both run in `DELETE` mode. In that mode a writer locks out readers. The 30 s busy timeout is what lets four Gunicorn workers share the file: they wait for the lock instead of failing.

`_bootstrap()` **runs at import time.** Importing anything from `store` creates and migrates the database as a side effect. `start_barnacle.sh` runs it once in the parent (`python -c "import store.db"`, under `set -e`) before Gunicorn starts, so workers don't race to create the schema on a fresh file. Each worker then runs it again on import, where it does nothing. A migration that raises in the parent stops the start script. A failed `ALTER` doesn't, because the `except` around it (below) hides it.

Full schema in [`appendix-b-sqlite-schema.md`](appendix-b-sqlite-schema.md).

### Migration philosophy

Forward-only and additive. New columns arrive as `ALTER TABLE ... ADD COLUMN` statements wrapped in `try/except`, which makes them idempotent — the second run raises "duplicate column" and is ignored. There is no version table; `meta` holds one-off markers such as `users_email_v1`.

For a single-file local store this is a reasonable trade. Two consequences are worth naming:

> **The bare** `except Exception: pass` **around each ALTER cannot distinguish "column already exists" from a real failure** — a locked database, a full disk, a corrupt file. In the failure case the application boots with a **silently incomplete schema** and fails later, somewhere unrelated. Catching only `sqlite3.OperationalError` and matching on the duplicate-column message would preserve idempotency without swallowing genuine errors. This is TKT-002 territory.

Several migrations are not additive. Two are on `users`, whose shape `CREATE TABLE IF NOT EXISTS` cannot upgrade. `backend/store/db.py :: _reconcile_legacy_users_table` handles a pre-authentication table, detected by its `username` / `password_hash` columns: it guards on `auth_sessions` being empty, then renames the old table aside and drops `auth_sessions` so the schema script can recreate both. `_migrate_users_to_email_v1` (2026-10) rebuilds the qiita-miint-era table (or this branch's interim classic_v1 one) into the one-account-per-email shape in one locked transaction, keeping every `user_id` and leaving sessions alone. Three more rewrite data:
- `_move_aggregation_filters_to_studies` copies each aggregation-level file filter (the pre-2026-09-30 shape) onto its studies, then clears it.
- `_clear_workspace_preps_v1` (TKT-105, marker `workspace_public_preps_v1` in `meta`) nulls every `project_studies.preps_json` once, so that enrichment writes back only public preps.
- An unconditional scrub blanks any legacy `auth_sessions.pat_encrypted` value.

All of them run at import time on every boot and are no-ops once done. Details in [`appendix-b-sqlite-schema.md`](appendix-b-sqlite-schema.md#migration-history).

### The facade

`store/__init__.py` re-exports everything flat, and most consumers write `from store import get_project`. Ten modules outside `store/` import a submodule directly, and each is a call site a future split will have to touch:
- `config.py` and `agent_harness.py`;
- `routes/study_routes.py` and `routes/auth_routes.py`;
- `helpers/auth_middleware.py`, `chat_turn.py`, `chat_history.py`, `sample_files.py`, `biom_samples.py` and `turn_log.py`.

The internal split has changed repeatedly as files were divided to stay under the repo's 750-line cap. The facade is what keeps those splits from rippling into every other call site.

---

*See also:* [`04-search.md`](04-search.md) *for the queries built on top of this layer ·* [`appendix-b-sqlite-schema.md`](appendix-b-sqlite-schema.md) *for the full schema ·* [`appendix-d-configuration.md`](appendix-d-configuration.md) *for pool sizes, TTLs, and budget variables ·* [`11-roadmap.md`](11-roadmap.md) *for the migration off direct PostgreSQL.*