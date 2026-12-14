# Active Tickets

> Known bugs and issues requiring attention.

---

---

## TKT-002: Silent Exception Handling Makes Debugging Difficult

**Severity:** Medium
**Status:** Open

### Description

Several `except Exception:` blocks swallow errors with `pass` or a silent fallback return, with no logging. When failures occur, debugging is hard because errors disappear.

### Affected Files (verified 2026-06-21)

- `qiita_explore/backend/routes/project_routes.py:42` — study-detail fetch/cache failure: `except Exception: pass` (user-facing study-add path)
- `qiita_explore/backend/routes/project_routes.py:69` — sample-context fetch failure: `except Exception: pass`
- `qiita_explore/backend/store/db.py:45` — bucket pars e failure: silent `return []`
- `qiita_explore/backend/store/db.py:202,207,212,217,222,228` — migration / ALTER TABLE failures swallowed
- `qiita_explore/backend/store/cache.py:107` — cache parse failure swallowed
- `qiita_explore/backend/store/crud.py:71` — silent swallow
- `qiita_explore/backend/store/merge_crud.py:22` — silent swallow
- `qiita_explore/backend/helpers/qiita_fetch.py:268-269, 276-277` (added 2026-08-29) — two bare `except Exception: pass` in `_get_or_fetch_full_samples` (cached-JSON decode failure and cache-write failure) — directly contradicts the "never silently" argument at `:137-139` of the same file



### Plan

- Add `logger.exception()` / `logger.warning()` to each block above
- For user-facing paths (Qiita fetch in `project_routes.py`), keep the fallback but log so the failure is visible in barnacle logs
- Prioritize `project_routes.py` (user-facing) first

---



## TKT-003: Undefined Variables on Qiita Fetch Failure

**Severity:** Medium
**Status:** Resolved

### Description

If Qiita fetch failed during study add, `preps`/`artifacts` could be unset, risking `NameError` downstream.

### Resolution (verified 2026-06-21)

`preps = []` is now initialized before the try block at `qiita_explore/backend/routes/project_routes.py:34`, and `artifacts` is only used inside the same try (for caching at :41), never downstream. Downstream guards on `if preps:` (:48). NameError risk eliminated. The remaining silent `except Exception: pass` at :42 is tracked under TKT-002.

---



## TKT-004: Race Condition in SSE Response (pin after "done")

**Severity:** Low
**Status:** Open

### Description

In the SSE handlers for global and project chat, if `pin_study_to_chat` fails *after* the SSE "done" message is already yielded, the error only logs and the user sees incorrect pinned-study state.

### Affected Files

- `qiita_explore/backend/routes/global_chat_routes.py` (SSE done handler)
- `qiita_explore/backend/routes/chat_routes.py` (SSE done handler)



### Plan

- Perform the pin operation before yielding the SSE "done" event (do work, then respond)
- If a pin fails after the response is sent, `logger.error()` for monitoring
- Consider client-side reconciliation of pinned state

---



## TKT-005: LLM Chat Context Retention (re-validate under agentic path)

**Severity:** Medium
**Status:** Open (likely addressed — needs verification)

### Description

Originally: the model forgot earlier filters across turns (e.g. "wild mouse studies" then "shotgun studies" dropped the mouse filter). Framed as a Gemma context-window limitation.

### Update (2026-06-21)

This predates the agentic tool-calling loop. Global chat now uses the OpenAI tool-calling path with full conversation history for tool-capable models (`qwen3` is the default; see `helpers/agent.py`, `config.model_supports_tools`). The original Gemma-specific framing is outdated.

### Plan

- Manually re-test the multi-turn filter scenario on the agentic path (`minimax-m2`, the default)
- If context is retained, close this ticket
- If not, investigate history truncation vs `context_budget_chars(model)` in `config.py`

**Update (2026-12-14):** web chat no longer windows history. Each turn replays every stored
turn since the compaction anchor, with its tool transcript (`helpers/chat_history.py ::
prepare_history`), and an LLM summary replaces older turns once they exceed the budget (newest
`HISTORY_KEEP_VERBATIM_TOKENS` = 20000 kept verbatim, `HISTORY_COMPACTION_RESERVE_TOKENS` = 16384
reserved). The 10-message cap survives only in the agent harness and `llm_chat`. The default model
is now `minimax-m2`; re-test there.

---

## TKT-006: Pin Studies in Chat Bar + Enter to Start Global Chat

**Severity:** Medium
**Status:** Resolved (core flows) — see caveat

### Description

From the Browse view, let users use the bottom composer: pin studies and press Enter to start a new global chat in one step.

### Resolution (verified 2026-06-21)

- Composer is enabled on browse: `canSend = (isChat || view.type === 'browse') && input.trim().length > 0 && !sending` (`qiita_explore/frontend/js/app_state.js:581`); composer no longer muted on browse (`qiita_explore/frontend/js/app_render.js:523`)
- Enter from browse creates/sends into a global chat: browse branch in `sendMessage` (`qiita_explore/frontend/js/app_state.js:380`)
- Pinning supported via `/pin <ids>` command → `pin_study_ids` payload (`app_state.js:367`)



### Caveat

The "pin directly from a study card / context chip" UX (vs. the `/pin` command) was not separately verified. If that interaction is still desired, open a focused follow-up ticket; otherwise close fully.

---



## TKT-007: Refactor Away from qiita_db.TRN / qiita_core (then delete both packages)

**Severity:** Low
**Status:** Open

### Description

The live app depends on two files outside `qiita_explore/`:

- `qiita_db/sql_connection.py` — the `TRN` PostgreSQL transaction context manager
- `qiita_core/configuration_manager.py` — pulled in transitively by `sql_connection.py`

Everything else in `qiita_db/` (~15 MB, 80+ modules) and `qiita_core/` is dead weight in the repo.

### Affected Files (verified 2026-06-21 — 4 importers, not 3)

- `qiita_explore/backend/routes/study_routes.py`
- `qiita_explore/backend/helpers/qiita_fetch.py`
- `qiita_explore/backend/helpers/sample_search.py`
- `qiita_explore/backend/services/study_service.py`



### Plan

- Replace `TRN` with a raw `psycopg2` connection or a thin local wrapper (template in commit `ed3fc3d8`)
- Remove `qiita_db` / `qiita_core` imports from the 4 files
- Verify tests pass and no `ImportError` at startup
- `git rm -r qiita_db/ qiita_core/`

**Update (2026-12-14):** one `TRN` call site remains, `helpers/sample_search.py ::
_get_candidate_ids`; the other three importers above moved to the pooled helpers. `qiita_core`'s
`qiita_config` is still imported by `helpers/pg_pool.py` and `helpers/qiita_accounts.py`.

---

## TKT-009: DuckDB / MIINT

**Severity:** Low
**Status:** Needs scoping

### Description

⚠️ The original description for this ticket was lost — the body had been accidentally duplicated from TKT-007. Only the title ("DuckDB, MIINT") survives. The real scope (what DuckDB and MIINT are meant to address here) needs to be re-written by the author before this can be actioned.

---



## TKT-010: BIOM Ingestion + Diversity Analysis

**Severity:** Medium
**Status:** Open (stub removed 2026-07-15 — see note)

### Description

The chat used to advertise a `compute_diversity` tool that was a hard stub, always returning *"Diversity analysis is not yet available."* This is the analysis payoff of the merge workflow: a user can merge BIOMs but cannot then analyze the result.

### Note (2026-07-15)

The stub (schema, dispatch branch, `_tool_compute_diversity`, its `_tool_label` entry, and its `GLOBAL_CHAT_SYSTEM_PROMPT` line) was removed as dead weight in a simplification pass — advertising a tool that always fails is worse UX than the model not knowing about it at all. The tool no longer exists; this ticket is now a from-scratch build, not a "finish the stub" task.

### Plan

- Ingest BIOM/OTU tables from a merge result bundle (merge already emits `result.tar.gz`; see `helpers/merge_executor.py`)
- Add a `compute_diversity` tool (schema in `agent_tools.py::TOOL_SCHEMAS`, dispatch in `execute_tool`, implementation as `_tool_compute_diversity`) to compute alpha/beta metrics: Shannon, Faith's PD, Bray-Curtis, UniFrac
- Emit a `segment_tool_result` with a renderable `ui_payload` (new branch in `ToolResultWidget`, frontend `components.js`)
- Coordinate with TKT-015 — diversity is only meaningful once the merge execution path is trustworthy



### Files Changed

- `qiita_explore/backend/helpers/agent_tools.py`
- `qiita_explore/backend/helpers/agent.py` (`_tool_label`)
- `qiita_explore/backend/config.py` (`GLOBAL_CHAT_SYSTEM_PROMPT`)
- `qiita_explore/frontend/js/components.js`

---



## TKT-011: Split Oversized Files (500-line cap)

**Severity:** Low
**Status:** Partially resolved

### Description

Files over the 500-line `qiita_explore/` cap (verified 2026-06-21):


| File                             | Lines | Tracked by |
| -------------------------------- | ----- | ---------- |
| `frontend/js/components.js`      | 630   | TKT-011    |
| `frontend/js/app_state.js`       | 626   | TKT-011    |
| `frontend/js/app_render.js`      | 570   | TKT-011    |
| `backend/helpers/agent_tools.py` | 548   | TKT-013    |
| `backend/helpers/qiita_fetch.py` | 532   | TKT-011    |
| `backend/routes/merge_routes.py` | 528   | TKT-014    |
| `backend/store/crud.py`          | 515   | TKT-011    |




### Resolution (verified 2026-07-14)

- `qiita_fetch.py`: 532 → 486 via query consolidation (TKT-029/030), **under cap**, no split needed (closes as TKT-040).
- `crud.py`: 515 → 412 via `global_chat_crud.py` extraction (TKT-015 predates this pass), **under cap**.
- `merge_routes.py`: 528 → 364 via `helpers/merge_helpers.py` extraction (this pass, see TKT-014), **under cap**.
- `components.js` (684), `app_state.js` (633), `app_render.js` (601), `agent_tools.py` (548) **remain over cap** — see TKT-038, TKT-036, TKT-037, TKT-013 respectively. The `app_actions.js` split proposed below for `app_state.js` was not done as a file split, but a chunk of its duplication was removed in-place (`streamChat`/`createProjChatAndSeed`/`createGlobalChatAndSeed`, see TKT-036).

### Update (verified 2026-08-17)

- `agent_tools.py`: 548 → 410, **now under cap** — closes as TKT-013 (see that ticket).
- `components.js` (738), `app_state.js` (754), `app_render.js` (646) **still over cap**, and all three have grown rather than shrunk since the last count — see TKT-038, TKT-036, TKT-037.
- `backend/tests/test_auth.py` is now 593 lines, newly over cap (not tracked by any existing ticket) — see the new item added at the end of this file.

### Plan (TKT-011 scope, remaining files only)

**components.js / app_render.js** — split along feature boundaries (TBD per file; see TKT-038, TKT-037).

---



## TKT-012: Merge Page Request Fan-outs

**Severity:** Low
**Status:** Open

### Description

Two spots in the merge page fan out parallel requests that could become expensive at scale:

1. `**MergesTab` mount** (`frontend/js/merge_workspace.js`): on load, fetches full workspace detail for every workspace in parallel via `Promise.all(list.map(...))`.
2. `**GlobalBiomSelector` Smart Select** (`frontend/js/merge_artifacts.js`, `handleApply`): fetches all missing study details in parallel (up to 5), no rate limiting / cancellation.



### Plan

- Lazy-load workspace detail in `MergesTab` on expand/hover (or batch on a short delay)
- In `GlobalBiomSelector`, fetch sequentially or add a concurrency limit

---



## TKT-013: Split agent_tools.py (over 500-line cap)

**Severity:** Low
**Status:** Closed — resolved

### Description

`qiita_explore/backend/helpers/agent_tools.py` was 548 lines (verified 2026-06-21), over the cap.

### Resolution (verified 2026-08-17)

Now **410 lines**, well under cap. `TOOL_SCHEMAS`/`ToolResult` already live in
`helpers/agent_tool_schemas.py` (281 lines) — the split this ticket proposed
already happened (see TKT-039, also closed). No further action needed.

---



## TKT-014: Split merge_routes.py (over 500-line cap)

**Severity:** Low
**Status:** Resolved (via helper extraction, not the route split)

### Description

`qiita_explore/backend/routes/merge_routes.py` is 528 lines (verified 2026-06-21), over the cap.

### Resolution (verified 2026-07-14)

Extracted the shared, pure (no-Flask) helpers `_get_artifacts`, `_type_filtered_artifacts`, `_resolve_artifact`, `_get_sample_ids` into new `helpers/merge_helpers.py`, imported by both `merge_routes.py` and `artifact_routes.py` — this also fixed a route-module-importing-from-route-module coupling (`artifact_routes.py` previously did `from routes.merge_routes import _get_artifacts`). This dropped `merge_routes.py` to 364 lines, **under the 500-line cap**, so the originally-proposed `merge_workspace_routes.py`/`merge_job_routes.py` route split is no longer needed.

### Files

- New: `qiita_explore/backend/helpers/merge_helpers.py`
- `qiita_explore/backend/routes/merge_routes.py`
- `qiita_explore/backend/routes/artifact_routes.py`

---



## TKT-015: Merge Executor Shipped in Dev-Only Mode

**Severity:** High
**Status:** Open

### Description

`qiita_explore/backend/helpers/merge_executor.py:3` carries a `TODO (before merging to master): replace _run_local with SFTP+SSH pipeline` — but the multi-LLM branch was merged to master with the local path still in place. The executor runs `conda run -n qiita python scripts/remote_merge.py` as a local subprocess (`merge_executor.py:100`), which only works if the serving host has the `qiita` conda env, the script, and local access to the BIOM files. On a real/remote deployment the merge job will fail.

### Plan

Choose one:

- **Finish the remote pipeline** — implement the paramiko SFTP+SSH path described in the TODO (upload BIOMs → ssh exec → download `result.tar.gz`); keep the same `on_status` interface.
- **Or gate/document local-only mode** — explicitly require the local `qiita` env and surface a clear error when prerequisites are missing, so master doesn't silently fail.



### Files

- `qiita_explore/backend/helpers/merge_executor.py`

---



## TKT-016: Parallelize Header Enrichment + Reuse Connection Pool

**Severity:** Medium
**Status:** Open

### Description

After the parallel sample probes complete, study headers are fetched in a plain sequential loop — `sample_search.py:200` (field-filter path) and `qiita_fetch.py:359` (pin path). Additionally, a fresh `ThreadedConnectionPool` is created on every search call (`sample_search.py:165`, `:229`), adding connection-setup latency to every request.

### Plan

- Fan out `_fetch_study_header` calls using the `ThreadPoolExecutor` already in scope; collect results with `as_completed`.
- Hoist the `ThreadedConnectionPool` to module scope in `sample_search.py`; size it to `pool_size` (default 16). Destroy + recreate only on connection errors.



### Files

- `qiita_explore/backend/helpers/sample_search.py:165`, `:200`, `:229`
- `qiita_explore/backend/helpers/qiita_fetch.py:359`

---



## TKT-017: Shared Cross-Worker Study Header Cache

**Severity:** Low
**Status:** Open

### Description

`_study_header_cache` is an in-process dict (`qiita_fetch.py:271`). Gunicorn spawns 4 workers; each worker cold-starts its own empty cache and re-fetches headers the first time it serves a request. The SQLite `study_detail_cache` table is already shared across workers and restarts.

### Plan

- Promote `_fetch_study_header_cached` to write through to the shared SQLite `study_detail_cache` (add a `header_json` TEXT column or reuse `detail_json`). Keep the in-process dict as an L1 TTL for the current worker.
- Schema migration required (`db.py` migrations list).



### Files

- `qiita_explore/backend/helpers/qiita_fetch.py:270–285`
- `qiita_explore/backend/store/db.py` (migration), `store/cache.py`

---



## TKT-018: Stream Sample-Search Results Incrementally

**Severity:** Medium
**Status:** Open

### Description

`search_studies_by_sample_meta` and `field_filter_search` block until all probes finish (or timeout), then return all matches at once. Users see nothing until the full scan completes. The SSE plumbing (`stream_agent` / `_execute_tool_call`) already supports streaming partial results per-event.

### Plan

- Refactor the probe loops to yield matched study IDs as `as_completed` fires them.
- Emit each batch as a `segment_tool_result_partial` SSE event (or reuse `token` events with a structured payload); frontend accumulates into the existing `InlineStudyCard` grid progressively.



### Files

- `qiita_explore/backend/helpers/sample_search.py:174–205`, `:239–260`
- `qiita_explore/backend/helpers/agent.py` (`_execute_tool_call`)
- `qiita_explore/frontend/js/components.js` (`ToolResultWidget`)

---



## TKT-019: Avoid Redundant Agent Synthesis Round

**Severity:** Low
**Status:** Open

### Description

When the tool-call loop ends on tool results and `final_had_synthesis` is False, a full extra LLM completion is fired (`agent.py:141–153` for Anthropic path, `:307–317` for OpenAI path). This adds latency on every agentic search. It is often avoidable: if the last tool result already contains enough context for the model to reply inline, we can prompt it to do so within the main loop rather than appending a synthesis pass.

### Plan

- Append a short system nudge before the last tool-result turn: *"Reply directly based on the results above. Do not call another tool."*
- Detect whether the model synthesized within the loop (`final_had_synthesis = True`) and skip the extra completion.
- Benchmark: compare round-trip latency with/without the extra pass on 10 representative queries.



### Files

- `qiita_explore/backend/helpers/agent.py:120–153`, `:275–317`

---



## TKT-020: Optional Production JS Precompile

**Severity:** Low
**Status:** Open

### Description

~4,000 lines across 10 Babel-type=text/babel script tags are transpiled in the browser on every page load. This is fine for development but adds ~1–2 s to first-paint on cold loads. The no-build dev workflow must be preserved.

### Plan

- Add an optional `build.sh` (or `make prod`) that runs `@babel/cli` over `frontend/js/*.js` into `frontend/js/dist/` and outputs a single `app.bundle.js` with cache-bust hash.
- `index.html` detects `?prod=1` (or a separate `index.prod.html`) and loads the bundle instead of the individual Babel-annotated scripts.
- Dev path unchanged: open `index.html` directly.



### Files

- `qiita_explore/frontend/index.html`
- New: `qiita_explore/frontend/build.sh`

---



## TKT-021: Metadata Cohort Builder + Export

**Severity:** Medium
**Status:** Open

### Description

Users want to filter samples across pinned studies by a shared metadata field (e.g. `host_scientific_name`, `body_site`, `empo_3`) and export the resulting sample set as CSV or a filtered BIOM bundle. This complements the merge workflow but is useful standalone for hypothesis generation.

### Plan

1. New backend route `POST /api/cohort/filter` — accepts `chat_id`, `field`, `values[]`; queries `sample_{study_id}` JSONB across pinned studies in parallel (reuse `field_filter_search` probe pattern); returns matched sample rows.
2. New backend route `GET /api/cohort/export?chat_id=&format=csv|biom` — streams the CSV/BIOM.
3. New agent tool `build_cohort` — wraps the filter route; result UI shows a summary + download button.
4. Frontend: `CohortBubble` component rendered by `ToolResultWidget` when `payload.kind === 'cohort'`.



### Files

- `qiita_explore/backend/routes/` (new `cohort_routes.py`)
- `qiita_explore/backend/helpers/agent_tools.py` (new tool)
- `qiita_explore/frontend/js/components.js` (`CohortBubble`)

---



## TKT-022: Cross-Study Metadata Field-Overlap Matrix

**Severity:** Low
**Status:** Open

### Description

Before merging studies, users need to know which sample metadata fields are shared across them. Currently there is no tool for this. A field-overlap matrix (studies × fields, colored by coverage %) would directly inform merge decisions.

### Plan

1. New agent tool `field_overlap` — accepts `study_ids[]`; queries `information_schema.columns` for `sample_{id}` tables or probes `sample_values` JSONB keys; returns a dict `{field → {study_id → pct_non_null}}`.
2. Frontend: `FieldOverlapMatrix` component — renders a heatmap-style table; highlights fields present in ≥80% of all studies as merge-ready candidates.
3. Wire into `InlineStudyCard` "Compare fields" action (or a slash command `/overlap 104 77 101`).



### Files

- `qiita_explore/backend/helpers/agent_tools.py`
- `qiita_explore/backend/helpers/sample_search.py` or new `helpers/cohort.py`
- `qiita_explore/frontend/js/components.js` (`FieldOverlapMatrix`)

---



## TKT-023: Merge Autopick Doesn't Check Deprecated / Human-Filtering / Primer Compatibility

**Severity:** High
**Status:** Open

### Description

Inspected real `prep_template` rows and `sample_values` JSONB (2026-07-01). `biom_autopick.py` only
filters candidate artifacts by `data_type` namespace (e.g. "16S") when auto-picking/validating a
merge. It does not check:

- `prep_template.deprecated` — a deprecated prep can be silently selected for a merge
- `prep_template.current_human_filtering` — a human-filtered prep can be merged with an
unfiltered one, silently mixing incomparable read sets
- `target_gene` / `target_subfragment` / `platform` — these live in per-sample `sample_values`
JSONB (Qiita duplicates prep-level fields onto every sample row) and are the real fine-grained
compatibility signal. Two "16S" preps sequenced with different primers (e.g. V3 vs V4) pass the
current namespace-only check but produce a biologically meaningless merged feature table.



### Plan

- Pull `deprecated`, `current_human_filtering`, `target_gene`, `target_subfragment`, `platform`
alongside the existing prep/artifact fields in `qiita_fetch._fetch_study_detail_from_qiita`
- Enforce in `biom_autopick.py`'s compatibility check: exclude `deprecated` preps by default,
block mixing `current_human_filtering` states, and treat `target_gene`/`target_subfragment`/
`platform` mismatches the same as a `data_type` mismatch
- Not blocking the MIINT migration — this is a correctness gap in the *current* merge code,
independent of whether/when MIINT replaces it



### Files

- `qiita_explore/backend/helpers/biom_autopick.py`
- `qiita_explore/backend/helpers/qiita_fetch.py` (`_fetch_study_detail_from_qiita`)

---



## TKT-024: `/api/search` Latency Variance (86ms–13.5s) — Unindexed Leading-Wildcard ILIKE

**Severity:** Medium
**Status:** Open

### Description

Benchmarked via `qiita_explore/backend/tests/benchmarks/search_latency.py` and `concurrent_bench.py`
(2026-07-04). Identical/similar queries against `/api/search` range from 86ms to 13.5+ seconds,
and 3/15 representative queries timed out outright (>10s).

Root cause, confirmed by reading `search_studies_with_sql`
(`qiita_explore/backend/services/study_service.py:148-244`): the query computes 4 correlated
subqueries per row (`num_samples` COUNT, `data_types` STRING_AGG via a 2-join, `num_preps` COUNT
DISTINCT, `is_gold` EXISTS) plus a relevance score, under `SELECT DISTINCT ... ORDER BY relevance DESC`, with `LIMIT`/`OFFSET` applied last. Postgres can't push `LIMIT` below a sort on a computed
column, so it materializes and scores **every** row matching `WHERE` before trimming — latency
scales with total matching-row count, not the 50-150 row cap.

Compounding this: every text predicate (`_keyword_clause_sql` in `services/llm.py:24-28`,
`build_relevance_score` in `study_service.py:125-145`) is `col ILIKE '%term%'` — a leading
wildcard defeats standard B-tree indexes, forcing sequential scans of `qiita.study` joined to
`qiita.study_person` (twice) on every search. Confirmed via `qiita-db-unpatched.sql:4290-4311`
that `study_title`/`study_abstract`/`study_alias` and `study_person.name`/`affiliation` have zero
supporting indexes.

There's already in-repo precedent for the fix: `patches/93.sql:41-54` added
`CREATE EXTENSION IF NOT EXISTS "pg_trgm"` + `GIN(... gin_trgm_ops)` trigram indexes to solve this
exact class of problem for a different table (`processing_job.command_parameters`).

### Plan

- New Postgres patch (e.g. `patches/9X.sql`) adding `pg_trgm` GIN trigram indexes on
`qiita.study.study_title`, `study_abstract`, `study_alias`, and `qiita.study_person.name`,
`affiliation`
- Re-run `search_latency.py`/`concurrent_bench.py` before/after to confirm the tail latency and
timeout rate drop
- Scoped out of the connection-pooling/cache fixes (TKT- around the same benchmarks) since this
touches schema on the externally-managed Qiita Postgres DB — needs a deliberate, separate
migration rather than an app-code change



### Files

- `qiita_explore/backend/services/study_service.py` (`search_studies_with_sql`, `build_relevance_score`)
- `qiita_explore/backend/services/llm.py` (`_keyword_clause_sql`)
- New: a `patches/*.sql` migration (see `patches/93.sql` for the precedent)

**Related (2026-09-12):** pure study-ID browse queries (`550`, `study id 550`) no
longer touch the `ILIKE` path at all — `browse_query_to_sql` short-circuits them to
`s.study_id = ANY(%s)` and the route skips the deep probe. Text queries are
unchanged; TKT-080 is the in-repo alternative to the upstream index.

**Related (2026-10-01):** the browse grid no longer waits for the deep pass. It sends a
`deep_search: false` request (measured 0.08–0.18 s on barnacle) and renders, while a
concurrent `deep_search: true` request (2–15 s: soil 15.1 s, infant gut 5.9 s) appends
the studies it adds. The top 5 results' `/detail` is preloaded one at a time. This
hides the latency from first paint; the server-side cost is unchanged, so this ticket
and TKT-080 stand.

**Update (2026-12-14):** re-measured 2026-12-12 in-process on barnacle against live Qiita (the
15 queries above, `/api/search` through `run.app.test_request_context`, since the benchmark
scripts can't sign in — TKT-046). Fast pass (`deep_search=false`): p50 1.1 s, range 0.22–15.3 s.
Deep pass: p50 21.5 s, range 16.4–31.0 s. The text SQL itself took 73–227 ms; 93–99% of the fast
pass is the sample-metadata re-rank, because `/api/search` calls `finalize_search_results →
score_studies_sample_layer` whether or not `deep_search` is set (`routes/study_routes.py`). Study
10317 (41,600 samples) hits the 15 s probe timeout every time. Skipping the sample layer on the
fast pass would make it the text-only pass the frontend assumes; re-benchmark after.

---

## TKT-025: Remove Unused `_qiita_fetch()` Helper — REVISED

**Severity:** Low
**Status:** Invalid — function IS used

### Important Finding (Plan Agent)

After deeper code review, `_qiita_fetch()` at lines 130, 144, 179, 207, 232, 414, 464, 491 **IS actively used** as a thin wrapper around `pooled_fetchall`. It cannot be removed.

**Revised:** Keep `_qiita_fetch()` but the mid-module import cleanup (TKT-028) may reveal opportunities for simplification.

### Files

- `qiita_explore/backend/helpers/qiita_fetch.py`

---



## TKT-026: Remove Redundant In-Memory Study Header Cache

**Severity:** Low
**Status:** Open

### Description

`helpers/qiita_fetch.py:266-279` defines `_study_header_cache` (module-level dict) which conflicts with the more sophisticated SQLite-based caching in `store/cache.py`. This creates two separate caching mechanisms that could lead to inconsistency.

### Plan

Remove:

```python
# REMOVE (lines ~266-279):
_STUDY_HEADER_TTL_SECONDS = 3600
_study_header_cache = {}
def _fetch_study_header_cached(study_id: int):
    """TTL-memoized wrapper around _fetch_study_header (hot path for pinned context)."""
```

Rely solely on `store/cache.py` (`get_study_detail_cache`, `upsert_study_detail_cache`).

**Impact:** ~15 lines removed, complexity reduction

### Files

- `qiita_explore/backend/helpers/qiita_fetch.py`

---



## TKT-027: Remove Legacy `test.ipynb`

**Severity:** Low
**Status:** Resolved

### Description

`qiita_explore/test.ipynb` appears to be a debugging artifact from development. Not part of the current workflow.

### Resolution (verified 2026-07-14)

Deleted (along with other stale `ezredbiom/` leftovers from the directory rename: `DNA Loaders.html`, `logo.png`, `qiita-mark-nobg.png`, `qiita-mark.png` — confirmed unreferenced).

Re-added as an empty file on 2026-10-08 (`51ff3ef0`), which broke CI's ruff step (an empty
`.ipynb` is invalid JSON); deleted again 2026-10-09.

### Files

- `qiita_explore/test.ipynb`

---



## TKT-028: Clean Up Mid-Module Imports in llm_helpers.py

**Severity:** Low
**Status:** Resolved

### Description

`helpers/llm_helpers.py:55-59` has imports placed mid-module (after function definitions) with some unused imports (`get_study_detail_cache`, `upsert_study_detail_cache`).

### Resolution (verified 2026-07-14)

Moved to the top import block. The same issue was found in `helpers/qiita_fetch.py` (a `from store import (...)` and `from helpers.llm_helpers import _truncate` sitting after a module-level assignment) and fixed the same way — confirmed no circular-import breakage (`llm_helpers.py` only imports `qiita_fetch` function-locally, at call time, to avoid a cycle).

### Files

- `qiita_explore/backend/helpers/llm_helpers.py`
- `qiita_explore/backend/helpers/qiita_fetch.py`

---



## TKT-029: Consolidate Duplicate Study Header Queries

**Severity:** Medium
**Status:** Resolved

### Description

`first_studies()` (lines 51-116) and `_fetch_study_header()` (lines 411-459) execute nearly identical SELECT queries with the same JOIN structure, column selections, and WHERE clauses (~40 lines of duplication).

### Resolution (verified 2026-07-14, done prior to this pass)

`_build_study_header_query()` + `_row_to_study_header()` now shared by both call sites; `qiita_fetch.py` dropped from 534 to 486 lines as a result (closes TKT-040 as unnecessary — see below).

### Files

- `qiita_explore/backend/helpers/qiita_fetch.py`

---



## TKT-030: Consolidate Sample Fetch Functions

**Severity:** Low
**Status:** Partially resolved

### Description

`_fetch_study_samples()` (lines 141-173) and `_fetch_full_sample_metadata()` (lines 228-244) have near-identical structure with minor parameter differences.

### Resolution (verified 2026-07-14)

`_fetch_sample_context_text` now delegates to `_fetch_full_sample_metadata` (dedup done). `_fetch_study_samples` and `_fetch_full_sample_metadata` were **not** merged — they return different shapes (3 named JSON keys vs. full `sample_values`); forcing a merge would change behavior at call sites for no real benefit. Closing the "merge into one function" part as won't-do; the actual duplication (the sample-context path) is deduplicated.

### Files

- `qiita_explore/backend/helpers/qiita_fetch.py`

---



## TKT-031: Extract Shared `request_utils.py`

**Severity:** Medium
**Status:** Partially resolved

### Description

`chat_routes.py` and `global_chat_routes.py` have ~150 lines of duplicated logic: SSE pin handling, report study handling, study ID parsing, pinned context building, message normalization, user_id extraction.

### Resolution (verified 2026-07-14)

Created `helpers/request_utils.py` with `parse_chat_stream_body()` (message/model/report_study_id/pin_study_ids parsing + validation), `build_full_msgs()`, `sse_response()` (the shared `Response(..., mimetype='text/event-stream', ...)` tail), and `stream_samples_report()` (the shared "load_samples" SSE step, using the `yield from ...; return (a, b)` idiom already established by `helpers/pin_flow.py`). Wired into both `chat_routes.py` and `global_chat_routes.py`, removing the now-unused `Response`/`stream_with_context` imports from both. **Not** wired into `project_routes.py`/`merge_routes.py` — checked and neither has the same duplicated shape (they don't handle chat-stream bodies or SSE `report_study_id`/`pin_study_ids`), so extending the import list there would just be dead imports.

### Files

- New: `qiita_explore/backend/helpers/request_utils.py`
- `qiita_explore/backend/routes/chat_routes.py`
- `qiita_explore/backend/routes/global_chat_routes.py`

---



## TKT-032: Consolidate SSE Streaming Patterns

**Severity:** Medium
**Status:** Open

### Description

`_stream_anthropic_agent()` and OpenAI streaming in `agent.py` have ~80+ lines of duplicated control flow: same iteration structure, tool execution pattern, final synthesis logic, SSE yield patterns.

### Plan

Extract base streaming class/function with common loop logic. Provider-specific code stays in subclass/method.

**Impact:** ~40 lines saved, improved maintainability

### Files

- `qiita_explore/backend/helpers/agent.py`

---



## TKT-033: Extract `useModelSelection()` Hook

**Severity:** Low
**Status:** Resolved

### Description

Model selection state is spread across `selectedModel`, localStorage (`llm:model`, `model:chat:<id>`), and sync effects in `app_state.js:31-44, 89-98`.

### Resolution (verified 2026-07-14, done prior to this pass)

Extracted to `hooks/useModelSelection.js`; `app_state.js` consumes it via `useModelSelection(view.chatId)`. No leftover inline model-selection state in `app_state.js`.

### Files

- `qiita_explore/frontend/js/app_state.js`
- New: `qiita_explore/frontend/js/hooks/useModelSelection.js`

---



## TKT-034: Consolidate Date Formatting

**Severity:** Low
**Status:** Resolved

### Description

Same date formatting (`toLocaleDateString('en-US', { month: 'short', day: 'numeric' })`) appears 4 times in `app_render.js`.

### Resolution (verified 2026-07-14, done prior to this pass)

`formatDate()` added to `utils.js`; `app_render.js` calls it at both usage sites. Zero remaining inline `toLocaleDateString` calls on dates in `app_render.js`/`components.js`.

### Files

- `qiita_explore/frontend/js/utils.js`
- `qiita_explore/frontend/js/app_render.js`

---



## TKT-035: Simplify Slash Command Matching

**Severity:** Low
**Status:** Resolved

### Description

`useMemo` in `app_state.js:628-632` recomputes on every keystroke unnecessarily.

### Resolution (verified 2026-07-14, done prior to this pass)

Replaced with a plain inline conditional; `useMemo` removed.

### Files

- `qiita_explore/frontend/js/app_state.js`

---



## TKT-036: Split `app_state.js` (672 → ~300 lines)

**Severity:** Low
**Status:** Open (dedup done, split still pending)

### Description

`app_state.js` is 672 lines, over the 500-line cap by 172 lines. As of 2026-07-14: 633 lines (after TKT-033/035 plus a new `streamChat()` + `createProjChatAndSeed()`/`createGlobalChatAndSeed()` extraction that deduplicated the project-chat vs. global-chat `sendMessage` branches). Still over cap — the file split below is unstarted.

### Update (verified 2026-08-17)

Now **754 lines** — grew, not shrank, since 633 (a chat-rename clobber fix
consolidated 6 duplicated `.slice(0, 60)` sites into a `truncateTitle()`
helper, netting a few added lines for the fix's own guard logic). The split
below is still unstarted and now more overdue.

**2026-10-01:** 1022 lines, against a cap now raised to 750. This session's chat
slash commands added only ~10 lines (new code went to `chat_slash.js`).

### Plan


| New File            | Contents                                                  | Est. Lines |
| ------------------- | --------------------------------------------------------- | ---------- |
| `sse_helpers.js`    | SSE event handlers, stream transformers                   | ~150       |
| `loaders.js`        | Expand existing: loadProjectDetail, loadGlobalChats, etc. | ~120       |
| `search_helpers.js` | doSearch function                                         | ~80        |
| `chat_actions.js`   | newProjChat, deleteProjChat, pinStudy, etc.               | ~100       |
| `app_state.js`      | Remaining hook (~200 lines)                               | ~200       |




### Files

- `qiita_explore/frontend/js/app_state.js`
- New split files in `qiita_explore/frontend/js/`

**Update (2026-12-14):** the line cap is now 750 (CLAUDE.md); this file is 1052 lines and still over it.

---

## TKT-037: Split `app_render.js` (601 → ~200 lines)

**Severity:** Low
**Status:** Open

### Description

`app_render.js` is 601 lines, over the 500-line cap by 101 lines.

### Update (verified 2026-08-17)

Now **646 lines** — still over cap, number stale, conclusion unchanged.

**2026-10-01:** 854 lines (cap now 750); the study page and chat widgets added
only call sites here.

### Plan


| New File               | Contents                    | Est. Lines |
| ---------------------- | --------------------------- | ---------- |
| `sidebar_renderer.js`  | Sidebar with projects/chats | ~170       |
| `browse_renderer.js`   | Browse grid, filters        | ~140       |
| `chat_renderer.js`     | Chat messages, segments     | ~160       |
| `composer_renderer.js` | Input composer, pin bar     | ~100       |
| `app_render.js`        | Topbar, modals, routing     | ~130       |




### Files

- `qiita_explore/frontend/js/app_render.js`
- New split files in `qiita_explore/frontend/js/`

**Update (2026-12-14):** the line cap is now 750 (CLAUDE.md); this file is 867 lines and still over it.

---

## TKT-038: Split `components.js` (689 → ~250 lines)

**Severity:** Low
**Status:** Open

### Description

`components.js` is 689 lines, over the 500-line cap by 189 lines. As of 2026-07-14: 684 lines — still over cap, split unstarted.

### Update (verified 2026-08-17)

Now **738 lines** — still over cap, number stale, conclusion unchanged.

**2026-10-01:** 875 lines (cap now 750); the chat widgets live in
`chat_study_widgets.js`, and only their dispatch and memo lines were added here.

### Plan


| New File            | Contents                               | Est. Lines |
| ------------------- | -------------------------------------- | ---------- |
| `model_picker.js`   | Model selection dropdown               | ~100       |
| `pinned_bar.js`     | Pinned studies UI                      | ~80        |
| `slash_commands.js` | Command palette                        | ~120       |
| `components.js`     | Remaining core components (~200 lines) | ~200       |




### Files

- `qiita_explore/frontend/js/components.js`
- New split files in `qiita_explore/frontend/js/`

**Update (2026-12-14):** the line cap is now 750 (CLAUDE.md); this file is 813 lines and still over it.

---

## TKT-039: Split `agent_tools.py` (548 → ~250 lines)

**Severity:** Low
**Status:** Closed — resolved

### Description

`agent_tools.py` was 548 lines, over the 500-line cap by 48 lines.

### Resolution (verified 2026-08-17)

`agent_tool_schemas.py` (281 lines, `TOOL_SCHEMAS` + `ToolResult`) already
exists and is the sole source of `TOOL_SCHEMAS` for every real consumer
(`agent.py`, `agent_harness.py`, `global_chat_routes.py`) — a stale
`agent_tools.py` re-export of it (with no actual consumer) was removed in
this pass. `agent_tools.py` itself is now 410 lines, under cap. The
`agent_tool_executors.py` split proposed below was not needed to get under
cap and was not done.

### Files

- `qiita_explore/backend/helpers/agent_tools.py`
- `qiita_explore/backend/helpers/agent_tool_schemas.py`

---



## TKT-040: Split `qiita_fetch.py` (535 → ~200 lines)

**Severity:** Low
**Status:** Closed — not needed

### Description

`qiita_fetch.py` is 535 lines, over the 500-line cap by 35 lines.

### Resolution (verified 2026-07-14)

TKT-029's query consolidation (plus the TKT-028 import hoist) dropped the file to 486 lines — under the 500-line cap without any file split. No further action needed.

### Files

- `qiita_explore/backend/helpers/qiita_fetch.py`

---



## TKT-041: `fresh_db` Test Fixture Doesn't Isolate Route-Level Tests From the Real Local DB

**Severity:** Medium
**Status:** Open

### Description

`tests/conftest.py`'s `fresh_db` fixture (autouse=True) is meant to give every test an isolated
SQLite DB: it sets `QIITA_EXPERIMENT_DB_PATH` to a `tmp_path`, deletes every `sys.modules` entry
whose name contains `'store'`, and reimports `store.db` so `DB_PATH` rebinds to the temp path.

That reimport only fixes modules matched by the `'store' in mod_name` filter. Any module that
imported specific names out of `store` at its own (one-time, collection-time) import —
e.g. `routes/chat_routes.py`: `from store import get_study_detail_cache, upsert_study_detail_cache, pin_study_to_chat, ...` — keeps a direct reference to the *original* function objects bound to
the *original* `DB_PATH` (the real default `qiita_explore/backend/data/projects.db`, not the fixture's
tmp_path). Route modules are never deleted from `sys.modules` because `'routes.chat_routes'`
doesn't match the `'store'` substring filter.

Practical effect: tests that go through `crud`/`db_conn` fixtures (which freshly `import store.crud`
per-test) are correctly isolated. Tests that exercise real routes via `app.test_client()` (e.g.
`test_api.py`, `test_chats.py`) route through already-imported `routes.*`/`run` modules and can
read/write the real local `projects.db` instead of the intended tmp_path.

Confirmed 2026-07-06: running `pytest tests/ --ignore=tests/e2e` applied a pending
`study_detail_cache` schema migration (`ALTER TABLE ... ADD COLUMN prep_metadata_json/ samples_json/total_samples`, already coded in `store/db.py:221-231`) against the real
`qiita_explore/backend/data/projects.db` rather than an isolated fixture DB. In that instance it was
harmless (additive migration, no row data changed — confirmed via full `sqlite3 .dump` diff), but
the same gap could let a test **write** fixture data into the user's real local project DB.

### Plan

- Either: reload every already-imported module that holds direct `from store import X` bindings
(not just modules matching `'store' in mod_name`), or
- Simpler: don't rely on deleting `sys.modules` at all — have `store/db.py` read `DB_PATH` lazily
(a function call, not a module-level constant) so `monkeypatch.setenv` is sufficient on its own
- Add a regression test: assert a route-level test (via `app.test_client()`) writing to the DB
does not appear in the real `qiita_explore/backend/data/projects.db` after the test session



### Files

- `qiita_explore/backend/tests/conftest.py` (`fresh_db` fixture)
- `qiita_explore/backend/store/db.py:12` (`DB_PATH` module-level constant)

---



## TKT-042: `/api/settings` Is Global, Not Per-User

**Severity:** High
**Status:** Resolved (2026-10-12) — the key can no longer be set from the browser; per-user keys are TKT-102

### Description

The settings endpoints are not scoped per user. Any authenticated user who saves an Anthropic
API key overwrites the key for **every other user**, and subsequent Anthropic requests are then
billed against whichever key was written last.

`routes/study_routes.py :: api_get_settings` and `api_post_settings` call
`store/crud.py :: get_setting` / `set_setting`, which read and write the shared `meta` table
(`SELECT value FROM meta WHERE key = ?` / `INSERT INTO meta(key,value) ... ON CONFLICT DO UPDATE`).
Neither function takes a `user_id` parameter. `config.py :: get_client` then resolves the Anthropic
key via `get_setting('anthropic_api_key')` with no user context.

This is pre-authentication code that was not re-scoped when multi-user auth landed (`6ddc3890`,
Jul 2026). Every other ownership-scoped query in the app filters on `g.user_id` in the WHERE clause
(`get_project`, `get_global_chat`, `get_workspace`, `get_merge_job`); settings were missed.

Verified 2026-07-18 by reading `crud.py` and both route handlers.

### Plan

- Preferred: add a `user_settings(user_id, key, value)` table with PK `(user_id, key)`, and give
`get_setting`/`set_setting` a required `user_id` argument
- Keep the existing `meta` table for genuinely global markers — it also stores `tinydb_imported`
and the legacy-claim marker (`store/legacy_claim.py`), so do **not** blanket-add a `user_id`
column to it
- Thread the caller's `user_id` into `config.py :: get_client`, or change how it resolves the key
- Note: `meta.anthropic_api_key` is currently stored in **plaintext**, in the same database whose
`auth_sessions.pat_encrypted` column is Fernet-encrypted. Worth encrypting as part of this work
- Add a test: user A sets a key; user B's `GET /api/settings` does not report it set; B setting a
key does not disturb A's

### Resolution (2026-10-12, with the classic-Qiita login)

The classic-Qiita login opened QiitaExplore to every verified Qiita user, so this was fixed in
the same change rather than deferred. Instead of per-user keys, the write path is gone:

- `POST /api/settings` is removed (`routes/study_routes.py`; it now answers 405), and
  `store/crud.py :: set_setting` with it. Nobody can replace the shared key from a browser.
- `GET /api/settings` reports `anthropic_key_set` from a key already in `meta` **or**
  `config.ANTHROPIC_API_KEY` (the server's `.env`).
- Frontend: the key prompt and `saveKey` are gone from `ModelPickerCard`
  (`frontend/js/components.js`); without a server key the Claude models are shown disabled,
  "not configured on this server".
- Tests: `tests/test_auth.py :: TestSettingsLocked`.

Still true: `config.py :: get_client` prefers a key already stored in `meta.anthropic_api_key`
over the env var. A key written through the old route stays in effect until that row is deleted
(deploy step in `DEPLOYING.md`). Per-user keys: TKT-102.



### Files

- `qiita_explore/backend/routes/study_routes.py` (`api_get_settings`, `api_post_settings`)
- `qiita_explore/backend/store/crud.py` (`get_setting`, `set_setting`)
- `qiita_explore/backend/config.py` (`get_client`)
- `qiita_explore/backend/store/db.py` (`meta` table DDL)
- Documented in `docs/02-authentication.md` § "Two places where tenancy does not hold"

---



## TKT-043: Artifact File Download Performs No Study-Level Authorization

**Severity:** High
**Status:** Partly resolved (2026-10-12) — access rule done for artifact routes, merge workspaces, study detail and the FASTQ/aggregation file query; the path allowlist and the 404 status below are still open

### Description

`routes/artifact_routes.py :: download_artifact_file` (`GET /api/artifacts/<artifact_id>/files/ <filepath_id>/download?study_id=<id>`) requires a session, then takes `study_id`, `artifact_id`,
and `filepath_id` straight from the request, resolves a path via `_resolve_artifact_file`, and
`send_file`s it.

It never calls `is_study_public(study_id)`. Compare `routes/study_routes.py :: api_study_detail`,
which gates on exactly that before returning study detail. There is also no ownership check —
artifacts are not owned by QiitaExplore users — so nothing constrains which study a caller may
read from.

Practical effect: any authenticated user can enumerate study/artifact/filepath id triples and
download files belonging to studies that are **not public**.

What the existing check does and does not do: `_resolve_artifact_file` resolves paths from the
artifact graph rather than from raw user input, calls `os.path.realpath`, verifies
`os.path.isfile`, and rejects a blocklist of roots (`_FORBIDDEN_ROOTS = ('/etc/', '/proc/', '/sys/', '/dev/', '/root/')`). That is a reasonable directory-traversal defense. It is not an
access-control check, and was not intended as one.

Verified 2026-07-18 by reading the handler and comparing against `api_study_detail`.

### Plan

- Add an `is_study_public(study_id)` gate at the top of the handler, returning **404** (not 403 —
do not leak existence) when it fails. `is_study_public` already exists in `helpers/qiita_fetch.py`
- Replace the `_FORBIDDEN_ROOTS` blocklist with an **allowlist**: resolve the realpath and require
it to sit under `QIITA_BASE_DATA_DIR`. A blocklist of five system directories does not enumerate
everything that should be off-limits
- Check whether `get_artifact_samples` and `get_artifact_sample_counts` in the same module need the
same gate
- Minor, same file: the "File not found on disk" case currently returns 403 via the `ValueError`
handler; 404 is the correct status
- Add tests: a non-public study's artifact returns 404 for an authenticated user; a path escaping
the data root is rejected; a legitimate public-study download still succeeds

### Resolution (2026-10-12, with the classic-Qiita login)

Every verified Qiita user can now log in and QiitaExplore does not resolve per-user Qiita
permissions, so every path that reads Qiita files serves **public artifacts of public studies
only**. Visibility is per artifact (a public study can hold private or sandboxed ones), and it is
read live, because the cached copy can be hours stale:

- `helpers/qiita_fetch.py :: public_artifact_ids(study_id)` — the study's public artifact ids,
  live; empty for a non-public study or a failed read (fails closed).
- `helpers/merge_helpers.py :: public_artifacts` (graph nodes for those ids) and `_get_artifacts`
  (the flat list filtered to them). This covers `routes/artifact_routes.py ::
  _resolve_artifact_file` (download), `get_artifact_samples`, `get_artifact_sample_counts`, and
  **merge workspaces**: validate, workspace samples, per-study samples and job submission.
- `routes/merge_routes.py :: add_study_to_merge_workspace` refuses a non-public study (404).
- `helpers/fastq_manifest.py :: _FILES_FROM` joins only public artifacts — the FASTQ manifest,
  the Sample Aggregation export and its file map.
- `helpers/study_detail.py` keeps a public study's non-public artifacts in the detail's chart but
  strips their `full_path` / `filepaths`.
- Tests: `tests/test_artifact_access.py`.

Still open from the plan above: the `_FORBIDDEN_ROOTS` blocklist is not yet an allowlist under
`QIITA_BASE_DATA_DIR`, and "File not found on disk" still answers 403. Private **preps'**
metadata and membership are tracked separately (TKT-105).



### Files

- `qiita_explore/backend/routes/artifact_routes.py` (`download_artifact_file`,
`_resolve_artifact_file`, `_FORBIDDEN_ROOTS`)
- `qiita_explore/backend/helpers/qiita_fetch.py` (`is_study_public`)
- Documented in `docs/02-authentication.md` § "Two places where tenancy does not hold"

---



## TKT-044: Merge Can Silently Substitute a Different Artifact Than the One Selected

**Severity:** High
**Status:** Open

### Description

An explicit user artifact selection can be silently discarded and replaced by autopick, so a merge
runs on a different artifact than the one the user ticked — and reports success.

**Root cause: there are two artifact lists**, built by different queries and cached in different
columns.

- `helpers/artifact_graph.py :: fetch_artifact_graph` → cached as `artifact_graph_json`. Covers all
of `qiita.study_artifact`, with parent edges, job nodes, per-file lists, and BFS-propagated
`data_type`. This is what the **tree UI renders** and what the user selects BIOMs from.
- `helpers/qiita_fetch.py :: _fetch_study_detail_from_qiita` → cached as `artifacts_json`, reached
via `helpers/merge_helpers.py :: _get_artifacts`. Prep-joined, `LIMIT 500`, `data_type` read
straight off the prep with no propagation. This is what **autopick, validate and submit** resolve
against.

In both `helpers/merge_helpers.py :: _resolve_artifact` and the submit handler in
`routes/merge_routes.py`, the pattern is:

```python
chosen = [a for a in artifacts if a["artifact_id"] in chosen_ids]
```

When `chosen` comes back empty it falls through to `autopick_artifact(...)` with no warning
returned to the caller. A BIOM present in the graph but absent from the prep-joined list — beyond
`LIMIT 500`, or not reachable through a prep join — means the user's explicit selection is dropped
and a different artifact is merged.

Given TKT-023 (autopick ignores primer/deprecation compatibility), the substituted artifact may not
even be biologically comparable.

Verified 2026-07-18 while documenting the merge subsystem.

### Plan

- Make an unresolvable explicit selection a **hard error**, not a silent fallback. If `chosen_ids`
is non-empty and resolves to nothing, return 4xx from validate/submit naming the artifact ids
that could not be resolved. Autopick should apply only when the user has chosen nothing
- Longer term, reconcile the two lists so the UI and the resolver agree on what exists. The graph is
the more complete source; consider resolving explicit selections against `artifact_graph_json` and
keeping the prep-joined list only for autopick's `data_type` reasoning
- Add a test: a workspace whose `chosen_artifact_ids` names an artifact absent from the prep-joined
list must fail loudly rather than merging an autopicked substitute



### Related issues found in the same area

- `store/merge_crud.py :: update_merge_job_status` overwrites `error_message` and `result_path`
unconditionally, including with `None`. Harmless under current call ordering; a future
intermediate status omitting `result_path` would erase it
- `validate` calls `check_namespace_compatibility(..., explicit_only=True)` while `submit` calls it
without the flag — a workspace can validate green and then be rejected at submit
- In `validate_merge_workspace`, a `get_biom_sample_ids` failure falls back to the study-level
sample list, which is a **superset** of actual BIOM membership — silently overstating the merge
overlap preview with no warning surfaced



### Files

- `qiita_explore/backend/helpers/merge_helpers.py` (`_resolve_artifact`, `_get_artifacts`)
- `qiita_explore/backend/routes/merge_routes.py` (`validate_merge_workspace`, `submit_merge_job`)
- `qiita_explore/backend/helpers/artifact_graph.py` (`fetch_artifact_graph`)
- `qiita_explore/backend/store/merge_crud.py` (`update_merge_job_status`)
- Documented in `docs/07-merge-and-biom.md` § "Two artifact lists, not one"

---



## TKT-045: `barnacle_backend_env.sh` Leaks Secrets Into Unpruned `.env.bak` Files

**Severity:** High
**Status:** Open (narrowed 2026-10-12) — the Fernet/PAT parts are obsolete: no qiita-miint token is stored (the qiita-miint login checks it once with `whoami` and drops it). Still open: the script's full-file backups, and existing `.env.bak.*` files that hold the LLM keys

### Description

`Qiita/barnacle_backend_env.sh` writes a full timestamped backup of the backend `.env`
(`.env.bak.<timestamp>`) on every invocation, and nothing ever prunes them. Those backups contain
secrets in plaintext:

- `OPENAI_API_KEY` / `API_KEY` (the NRP-Nautilus LLM key)
- `QIITA_EXPLORE_PAT_ENCRYPTION_KEY` (the Fernet key protecting every stored Qiita PAT)

The Fernet key is the serious one. `helpers/pat_crypto.py` deliberately keeps that key **out of
SQLite** so a leaked database file or backup does not also leak long-lived Qiita bearer
credentials — its module docstring says exactly this. Scattering plaintext copies of the key across
timestamped files on the deployment host partly defeats that design: an attacker holding the SQLite
file plus any one `.env.bak.*` has both halves.

Note: `Qiita/barnacle_backend_env.sh` is tracked in git but currently **deleted from the working
tree** ( `D` in `git status`). Read it with `git show HEAD:Qiita/barnacle_backend_env.sh`.

**Update (2026-10-12):** there is no PAT ciphertext and no Fernet key to protect: the qiita-miint
login (now beside classic-Qiita login) checks a token once with `whoami` and never stores it. The
key-rotation bullet below is obsolete. The variables the script pins (`QIITA_CONTROL_PLANE_URL`,
`QIITA_PUBLIC_LOGIN_URL`, and deleting `QIITA_LOGINROCKET_URL`) are live again for that login, so
the script still has a job; its full-file backups are the problem. What remains: stop the
full-file backups before the script is run again, and prune the `.env.bak.*` files already on
barnacle (they hold `API_KEY` / `OPENAI_API_KEY`, possibly `ANTHROPIC_API_KEY`).

Found 2026-07-18 while documenting operations.

### Plan

- Decide first whether the script should be restored or is intentionally gone. If gone for good, the
remaining task is cleaning up `.env.bak.*` files already on the barnacle host
- Stop taking full-file backups. The script's purpose is idempotently pinning a few keys
(`QIITA_CONTROL_PLANE_URL`, `QIITA_PUBLIC_LOGIN_URL`, and deleting `QIITA_LOGINROCKET_URL`) — an
in-place edit, or a backup of only the changed lines, is sufficient
- If a backup is genuinely wanted, keep exactly one (`.env.bak`, overwritten) and `chmod 600` it
- Audit the barnacle host for existing `.env.bak.*` files and remove them. Confirm `.gitignore`
covers `.env.bak.*`, not just `.env`
- Consider rotating `QIITA_EXPLORE_PAT_ENCRYPTION_KEY` given unknown exposure duration. Rotation
invalidates every stored PAT ciphertext; `store/auth_store.py` has no re-encryption path, and
`helpers/auth_middleware.py` revokes sessions whose PAT fails to decrypt — so rotation degrades
gracefully into "everyone logs in again" rather than breaking

---



## TKT-046: e2e Test Suite and Benchmarks Are Dormant Under the New Auth Middleware

**Severity:** Medium
**Status:** Open

### Description

Found 2026-07-15 while auditing test/benchmark coverage during a simplification pass. Since the
paste-PAT auth middleware landed (`helpers/auth_middleware.py`, default-deny + CSRF on
state-changing requests), several pieces of test/ops tooling that talk to a live backend over bare
HTTP have gone quietly dark instead of failing loudly:

- `run_tests.sh:29` preflights with `curl -sf "$BARNACLE_URL/api/systems"` — a protected endpoint —
and hard-fails with "Backend not reachable" before running anything except `--unit`, even when the
backend is actually up.
- `tests/e2e/conftest.py:33` health-checks `requests.get(f"{BASE}/api/global-chats")` with no
session cookie → 401 → every e2e test in the module skips via `pytest.skip("barnacle backend unhealthy: 401")`. This reads as "backend down," not "backend requires auth."
- `tests/e2e/parity_helpers.py`'s `stream_chat`/`search_ids` helpers (used by 6 of 7 e2e test files)
have no cookie/CSRF handling, so even if the preflight were fixed, the actual requests would still
401/403.
- `tests/benchmarks/{search_latency,concurrent_bench}.py` POST to `/api/search` and
`cache_bench.py`/`cache_hit_rate.py` GET `/api/studies/<id>/detail` — same problem, same result
(401, or a wrong 0%-hit-rate reading in `cache_hit_rate.py` since it swallows the error instead of
failing).

Net effect: the e2e suite has likely been passing-by-skipping (or failing at the wrong step) for as
long as auth has been live, and nobody would notice from CI output alone. TKT-024's plan to
"re-run `search_latency.py`/`concurrent_bench.py` before/after" to confirm a latency fix is currently
not actionable as written.

### Plan

- Give `tests/e2e/conftest.py` and the 4 benchmark scripts a way to obtain a session: either mint a
test PAT session directly against `store/auth_store.create_session(...)` (bypassing the real Qiita
OIDC round-trip, similar to what `tests/test_auth.py` does for unit tests) or perform a real
`/auth/connect` with a test token if one is configured for the target environment.
- Thread the resulting session cookie + `csrf_token` through `requests.Session()` in
`parity_helpers.py` and each benchmark script's request calls.
- Fix `run_tests.sh`'s preflight to hit a genuinely public endpoint (`/api/auth/login-url` or
`/api/auth/me`, both in `auth_middleware.PUBLIC_ENDPOINTS`) instead of `/api/systems`.
- Once re-armed, re-run the e2e suite once to confirm it actually exercises real assertions again,
not just green-via-skip.

**Update (2026-10-12):** the e2e tier no longer needs a test PAT. It logs in once
through classic-Qiita `POST /api/auth/login` as `QIITA_TEST_EMAIL` / `QIITA_TEST_PASSWORD`
(`tests/e2e/auth_client.py :: AuthedClient`), and `run_tests.sh` / `run_full_suite.sh` preflight
against the public `/api/auth/me`. The benchmark scripts are still unauthenticated.



### Files

- `qiita_explore/backend/run_tests.sh`
- `qiita_explore/backend/tests/e2e/conftest.py`
- `qiita_explore/backend/tests/e2e/parity_helpers.py`
- `qiita_explore/backend/tests/benchmarks/{search_latency,concurrent_bench,cache_bench,cache_hit_rate}.py`



### Files

- `Qiita/barnacle_backend_env.sh` (tracked, deleted from working tree)
- `qiita_explore/backend/helpers/pat_crypto.py` (the design this undermines)
- `.gitignore`
- Documented in `docs/09-operations.md` § routine maintenance

**Update (2026-12-14):** `tests/benchmarks/search_latency.py` is also stale beyond auth: it posts to
a hardcoded `http://localhost:5001` and counts `r.json().get("studies")`, but `/api/search` returns
its rows under `results`, so every query reports 0 studies.

---

## TKT-047: Unit Tests Fail Unless `QIITA_EXPLORE_ALLOWED_ORIGINS` Is Manually Cleared

**Severity:** Medium
**Status:** Resolved (2026-10-12) — `tests/auth_helpers.py :: configure` pins `ALLOWED_ORIGINS = []`, `PUBLIC_ORIGIN`, the cookie settings and `CLIENT_IP_HEADER` on each freshly imported app, and every route test logs in with a matching `Origin`. The master-era PAT/whoami test classes named below no longer exist; the restored qiita-miint connect is tested in `tests/test_miint_connect.py`, which uses the same `configure`

### Description

`qiita_explore/backend/tests/test_auth.py` fails 15 of its 41 tests on a normal developer
checkout, with every failure reading `{'error': 'origin not allowed'}` / `403`. Nothing is
wrong with the code — it's environmental:

- `config.py:6` calls `load_dotenv()`, which picks up `qiita_explore/.env`.
- That file sets `QIITA_EXPLORE_ALLOWED_ORIGINS` to the dev origins
(`http://127.0.0.1:5503`, `http://localhost:5503`, `http://127.0.0.1:3000`,
`http://localhost:3000`).
- `_origin_allowed()` (`routes/auth_routes.py:39`) therefore requires a matching `Origin`
header, and Flask's test client sends none → every `POST /api/auth/connect` 403s, which
cascades through `TestAuthRoutes`, `TestPeriodicReverify` and `TestCrossUserIsolation`.

`QIITA_EXPLORE_ALLOWED_ORIGINS="" pytest tests/` passes 103/103. The failure mode is
confusing (it looks like an auth regression), and it silently punishes anyone who runs the
suite the obvious way.

### Plan

- Pin the origin config inside the `_app` fixture the same way it already pins
`PAT_ENCRYPTION_KEY` / `SESSION_COOKIE_SECURE` (`tests/test_auth.py:81-83`):
`config.ALLOWED_ORIGINS = []`. That makes the suite independent of whatever `.env`
happens to be on the machine.
- Consider whether `load_dotenv()` should be skipped under pytest entirely — several other
config values are equally environment-sensitive.



### Files

- `qiita_explore/backend/tests/test_auth.py` (`_app` fixture)
- `qiita_explore/backend/config.py:6, 104-107`
- `qiita_explore/.env` (untracked, local)

---

---



## TKT-048: Project Chat Derives Two Budgets From the Same Context Window

**Severity:** High
**Status:** Open

### Description

`routes/chat_routes.py:104` hands `_build_project_study_context` the **entire**
`context_budget_chars(model)`, and then line 122 adds `_build_pinned_reports_context`,
which allocates a further 65% of the *same* window via `_pinned_per_study_budget`. The two
consumers never see each other's share. On `gpt-oss` (430,752 chars) that is up to
430,752 + 279,985 = **710,737 chars into a 131k-token window**.

`_pinned_per_study_budget`'s docstring claims the 0.65 factor prevents "fail at the API
rather than degrade" — but the guarantee is asserted one level below where allocation
actually happens, so it cannot hold.

### Plan

One allocator per request that splits `context_budget_chars(model)` into named shares
(project / pinned / history) and passes each consumer its slice, instead of each consumer
re-deriving from the total. Every future context consumer otherwise makes this worse
silently.

### Files

- `qiita_explore/backend/routes/chat_routes.py:104,122`
- `qiita_explore/backend/helpers/pinned_context.py :: _pinned_per_study_budget`
- `qiita_explore/backend/helpers/llm_helpers.py :: _build_project_study_context`

---



## TKT-049: `_resolve_user` Silently Misfiles a Lost Identity Into the Legacy Bucket

**Severity:** Medium
**Status:** Open

### Description

`store/db.py:31` `_resolve_user` maps an empty `user_id` to the literal `"default"` — the
legacy pre-auth bucket. It is **not** currently a live second identity path: default-deny
(`helpers/auth_middleware.py:107`) guarantees `g.user_id` is a real principal on every
route, and `store/legacy_claim.py:12` addresses the legacy rows by their own literal. (Update
2026-10-12: `store/legacy_claim.py` and the claim routes were removed;
rows still owned by `"default"` are now unreachable.)

But it converts "identity was lost" from a crash into a silent write into another tenant's
bucket, and `store/merge_crud.py` doesn't call it at all — so the store runs two ownership
conventions side by side.

### Plan

Make `_resolve_user` raise on empty, or delete it and pass `user_id` through. The two tests
that use `"default"` (`tests/test_auth.py:306,318`) pass it explicitly and are unaffected.
Same for the `user_id: str = "default"` default arg at `helpers/llm_helpers.py:221` — both
callers pass it. Decide one convention and apply it to `merge_crud.py` too.

### Files

- `qiita_explore/backend/store/db.py:30-31`, `store/merge_crud.py`, `helpers/llm_helpers.py:221`

---



## TKT-050: Pre-Migration Pinned Rows Can Never Get Their Title Backfilled

**Severity:** Low
**Status:** Open

### Description

`store/cache.py :: pin_study_to_chat` early-returns `True` when the study is already pinned,
so a row written before the `study_title` column existed keeps `NULL` forever — re-pinning
does not heal it. The frontend's "fall back to the bare study ID" path is therefore
permanent for those rows rather than transitional.

### Plan

Replace the early return + `INSERT OR IGNORE` with
`ON CONFLICT(chat_id, chat_scope, study_id) DO UPDATE SET study_title = COALESCE(excluded.study_title, study_title)`,
keeping the cap check.

### Files

- `qiita_explore/backend/store/cache.py :: pin_study_to_chat`

---



## TKT-051: ~15 Frontend Call Sites Still Fail Silently

**Severity:** Medium
**Status:** Open

### Description

`utils.js :: apiJson` now collapses the `res.ok` + `res.json().catch` + message-extraction
pattern, and the four pin/claim sites use it. These still do `if (res.ok) { … }` with no
else — the same "a failed request renders as empty data" bug that made an expired session
look like a lost chat:

`app_state.js` — `loadProjects`, `fetchProjectDetail`, `loadGlobalChats`, `loadFirstStudies`,
`createProject`, `addStudyToProject`, `removeStudy`, `doSearch`.
`merge_workspace.js` — lines 78, 90, 120, 134, 276, 393.

### Plan

Convert each to `apiJson` with a `setCompErr`/local error path. Mechanical, but a large
diff — deliberately left out of the /simplify pass, which was scoped to the reviewed diff.

### Files

- `qiita_explore/frontend/js/app_state.js`, `qiita_explore/frontend/js/merge_workspace.js`

---



## TKT-052: Browse Staging Enforces No Pin Cap

**Severity:** Low
**Status:** Open

### Description

`app_render.js` appends to `ctxStudies` unboundedly, but the server enforces
`PINNED_STUDIES_PER_CHAT_CAP` (10) per pin. A user can stage 15 studies in browse and only
learn at send time that 5 were rejected — `pinStagedStudies` reports the failures, but after
the fact.

Related: `pinStagedStudies` issues N sequential POSTs before the stream opens, adding N
round-trips to time-to-first-token. `helpers/qiita_fetch.py :: _pin_studies_validated`
already accepts a **list** and already returns `(pinned_now, invalid, rejected, all_pinned)`
— the exact aggregation the client rebuilds by hand.

### Plan

Expose the batch primitive: `POST /global-chats/<id>/pinned` with `{study_ids: [...]}`
returning that 4-tuple, and have browse enforce the cap at stage time so rejection is
immediate rather than deferred. Removes both the round-trip fan-out and the duplicated
cap policy.

### Files

- `qiita_explore/backend/routes/global_chat_routes.py`, `qiita_explore/frontend/js/app_state.js`

---



## TKT-053: Full SearchIntent Model (deferred)

**Severity:** Low
**Status:** Open

### Description

Metadata-aware relevance scoring (Part 1) ships typed `entities[]` with PI-only veto
and `applied_filters` visibility. A fuller `SearchIntent{user_intent, semantic_query, entities, filters}` model would generalize filters (date_after, sample_count_min,
disease/host/geography entity types) and unify browse, agent, and legacy chat planners.

Nothing in the current product needs date or sample-count filtering yet — defer until
a concrete caller requires it.

### Plan

Design `SearchIntent` as a shared planner output consumed by all three search entry
points. Keep `resolve_pi` deterministic; add filter types incrementally with DB-backed
resolution only where a real entity exists.

### Files

- `qiita_explore/backend/services/relevance.py` (extend)
- `qiita_explore/backend/helpers/agent_tools.py`
- `qiita_explore/backend/services/llm.py`
- `qiita_explore/backend/helpers/llm_helpers.py`

---



## TKT-054: Split `test_auth.py` (over 500-line cap)

**Severity:** Low
**Status:** Resolved (2026-10-12) — rewritten for the two logins and split: `test_auth.py` (about 525 lines, under the current 750 cap), `test_login_limiter.py`, `test_users_migration.py`, `test_artifact_access.py`, `test_miint_connect.py`. The periodic-reverify class named below is obsolete (it re-verified stored PATs); the classic-Qiita re-check is `test_auth.py :: TestRecheck`

### Description

`qiita_explore/backend/tests/test_auth.py` is 593 lines (verified
2026-08-17 during a dead-code/simplification pass), over the 500-line cap.
Not previously tracked — every other file that was over cap already had a
ticket (TKT-011 and children); this one grew past the cap since the last
audit.

### Plan

Split along its existing `Test*` class boundaries (session lifecycle,
periodic reverify, cross-user isolation, etc. — see the class list) into
2-3 files under `tests/`, e.g. `test_auth_sessions.py` +
`test_auth_isolation.py`. No production code changes required.

### Files

- `qiita_explore/backend/tests/test_auth.py`

---



## TKT-055: `search_studies_with_sql` Param Order May Not Match WHERE-Clause Text Order

**Severity:** High
**Status:** Resolved (2026-08-30 — confirmed live exactly as predicted: every keyword+data_types search failed with `malformed array literal: "Metagenomic"`. Params reordered to match the rendered WHERE text; pinned by `test_params_bind_in_rendered_sql_order`; docs/04-search.md updated.)

### Description

Found 2026-08-17 while adding tag-based search (`build_tag_filter`,
threaded through as `search_studies_with_sql(..., tags=...)`).

`services/study_service.py :: search_studies_with_sql` builds
`topic_where = "(custom_sql_where) AND dt_sql AND tag_sql AND
(pi_filter_sql)"` — `custom_sql_where`'s own placeholder(s) occur
**textually before** `dt_sql`'s in the assembled string. But `full_params`
is built as `score_params + dt_params + tag_params + list(params) +
list(pi_filter_params or [])` — `dt_params`/`tag_params` are placed
**before** `list(params)` (the params for `custom_sql_where`), the reverse
of their text order. psycopg2 substitutes `%s` strictly left to right
(explicitly called out as "load-bearing" in `docs/04-search.md`), so if
this reading is correct, `dt_params`/`tag_params` bind into
`custom_sql_where`'s placeholder(s) and vice versa.

This is not a rare edge case: `helpers/agent_tools.py ::
_tool_search_studies` (the agent's primary search tool) calls
`build_where_from_plan()` — which always returns exactly one placeholder,
`unnest(%s::text[])`, whenever any keyword is present — **and** frequently
also passes a non-empty `data_types` (auto-detected via `detect_data_types`
for common terms like "shotgun"/"WGS", or explicit). Both non-empty
simultaneously is the normal case for that tool, not exceptional.

Worked example: `data_types=["Metagenomic"]`, `custom_sql_where` from a
keyword search. Per the (apparent) order bug, the WHERE clause's first
placeholder (`unnest(%s::text[])`, meant for the keyword array) would
receive `"Metagenomic"` (a plain string) instead — `unnest('Metagenomic'::
text[])` is not a valid Postgres array literal and should raise, while the
data-type `IN (%s)` placeholder would receive a Python list where a scalar
is expected.

**Why this wasn't caught by tests**: no test in this repo exercises
`search_studies_with_sql` against a real Postgres connection — everything
either mocks `pooled_fetchall` entirely or runs in an environment (like the
one this was found in) with no live DB access at all. If the query does
error at runtime, `helpers/agent.py :: _execute_tool_call`'s try/except
would catch it and surface "Tool search_studies failed: ..." to the model
rather than crashing the app — a failure mode that degrades the search
experience without necessarily looking like *this specific* cause.

**Not fixed as part of the tags work**: this predates tag support (the same
issue already existed between `dt_params` and `params`); the docstring and
`docs/04-search.md` both describe the current order as intentional, and
this environment has no live Postgres to verify a reorder wouldn't itself
break something not yet understood. `tags` was threaded through matching
the *existing* convention, not correcting it.

### Plan

- Verify against a real Postgres instance (barnacle or equivalent): run
  `_tool_search_studies` with both a keyword and a `data_types` filter set,
  confirm whether it errors or silently returns wrong results.
- If confirmed: reorder to `score_params + list(params) + dt_params +
  tag_params + list(pi_filter_params or [])` (matching actual WHERE-text
  left-to-right order), update the docstring and
  `docs/04-search.md`'s "Parameter binding order is load-bearing" section
  to match, and add an integration test that exercises this against a real
  (or properly mocked-at-the-SQL-driver-level) query — the existing mocks
  patch `pooled_fetchall` entirely, which cannot catch a param/placeholder
  mismatch.

### Files

- `qiita_explore/backend/services/study_service.py :: search_studies_with_sql`
- `qiita_explore/backend/helpers/agent_tools.py :: _tool_search_studies`
- `docs/04-search.md` § "Parameter binding order is load-bearing"

---



## TKT-056: `purge_expired_sessions()` Is Never Called — `auth_sessions` Grows Unboundedly

**Severity:** Medium
**Status:** Partially resolved (2026-10-12) — runs on every successful login and also deletes revoked rows older than 7 days; nothing runs it when nobody logs in

### Description

Found 2026-08-27 during a dead-code/simplification pass. `store/auth_store.py:165`
`purge_expired_sessions()` is fully implemented (hard-deletes rows past
`absolute_expires_at`, keeps revoked rows for audit) but has zero call sites anywhere
in the app — no route, no cron, no startup hook. Expired session rows accumulate in
`auth_sessions` forever.

### Plan

Call `purge_expired_sessions()` opportunistically inside `create_session()` (garbage-collect
expired rows on every new login) — no new infra/cron needed, low risk since login is
infrequent per user.

**Done (2026-10-12):** `routes/auth_routes.py :: api_auth_login` calls it on every successful
login, and `store/auth_store.py :: purge_expired_sessions` now also deletes revoked rows whose
`revoked_at` is more than 7 days old (kept that long for audit). Remaining: a quiet deployment
purges nothing until someone logs in; a periodic sweep would close that if it ever matters.

### Files

- `qiita_explore/backend/store/auth_store.py :: purge_expired_sessions`, `create_session`

---



## TKT-057: Dead `close_pool()` in `pg_pool.py`

**Severity:** Low
**Status:** Resolved (2026-08-29 simplification pass — function deleted)

### Description

Found 2026-08-27. `helpers/pg_pool.py:51` `close_pool()` has zero call sites anywhere in
the app. There is no shutdown-hook infrastructure in this codebase (Gunicorn workers are
just killed) that would ever invoke it.

### Plan

Remove `close_pool()` as dead code.

### Files

- `qiita_explore/backend/helpers/pg_pool.py`

---



## TKT-058: Unused `dst_chats_tbl` + Raw String Literal Instead of `SCOPE_PROJECT` in `chat_move.py`

**Severity:** Low
**Status:** Resolved (2026-08-29 — `dst_chats_tbl` was already gone by then; the raw `"project"` literal at :100 now uses `SCOPE_PROJECT`)

### Description

Found 2026-08-27. `store/chat_move.py:73` (`_move_chat_between_scopes`) computes
`dst_chats_tbl = "project_chats" if to_scope == SCOPE_PROJECT else "global_chats"` but
never references it — the INSERT branches (~lines 101, 112) instead hardcode
`INSERT INTO project_chats` / `INSERT INTO global_chats` behind a raw
`if to_scope == "project":` string check. This is inconsistent with the
`SCOPE_PROJECT`/`SCOPE_GLOBAL` constants (`store/cache.py:8-9`) already used earlier in
the same function (`from_scope == SCOPE_PROJECT`). Confirmed via pyflakes: "local variable
'dst_chats_tbl' is assigned to but never used."

### Plan

Replace the raw `to_scope == "project"` literal with the `SCOPE_PROJECT` constant for
consistency, and either use `dst_chats_tbl` in the INSERT branches or remove the unused
variable — whichever reads cleaner once the constant is fixed (the two INSERT branches
have differing column lists, so a full merge into one dynamic query may not be worth it).

### Files

- `qiita_explore/backend/store/chat_move.py :: _move_chat_between_scopes`

---



## TKT-059: Duplicated SSE Segment-Building Loop (`chat_routes.py` / `global_chat_routes.py`)

**Severity:** Medium
**Status:** Resolved (checked 2026-12-14)

### Description

Found 2026-08-27, extends the gap TKT-031 explicitly left open. The loop that consumes
`stream_agent()` events and builds `segments_list`/forwards SSE events is byte-for-byte
identical in `routes/chat_routes.py` (~lines 196-233) and
`routes/global_chat_routes.py` (~lines 154-192) — same `agent_start`/`token`/
`segment_tool_call`/`segment_tool_result` branching, same `segments_list`/`current_text`
bookkeeping. Only the `stream_agent(...)` call itself differs (`system_prompt`, `scope`,
`tools`, and global-only `deep_search`).

### Plan

Extract the loop body into a shared generator in `helpers/request_utils.py` (which already
holds this kind of shared route logic per TKT-031) — e.g. a function that takes the
`stream_agent()` event iterator plus a mutable `assistant_parts` list, yields SSE-ready
events, and hands back the built `segments_list`. Both routes iterate the shared generator
instead of duplicating ~35 lines each.

### Files

- New/extended: `qiita_explore/backend/helpers/request_utils.py`
- `qiita_explore/backend/routes/chat_routes.py`, `qiita_explore/backend/routes/global_chat_routes.py`

**Resolution:** the loop was consolidated in #11 (85adcd26, 2026-09-03) into
`helpers/chat_turn.py :: stream_chat_turn`, which both stream routes now call with their own
context builder, tool set and persist callback.

---

## TKT-060: Duplicated PATCH Dispatch Logic (`api_update_chat` / `api_update_global_chat`)

**Severity:** Low
**Status:** Open

### Description

Found 2026-08-27. `api_update_chat` (`chat_routes.py:70-95`) and `api_update_global_chat`
(`global_chat_routes.py:62-87`) have identical title/pinned/archived PATCH validation and
dispatch logic, differing only in which store setter is called
(`update_chat_title` vs `update_global_chat_title`, `set_chat_pinned` vs
`set_global_chat_pinned`, `set_chat_archived` vs `set_global_chat_archived`).

### Plan

Extract a shared helper in `helpers/request_utils.py` that takes the request `data` plus
the three scope-specific setter functions and returns either the result dict or an error
tuple; both routes call it.

### Files

- `qiita_explore/backend/helpers/request_utils.py`
- `qiita_explore/backend/routes/chat_routes.py :: api_update_chat`
- `qiita_explore/backend/routes/global_chat_routes.py :: api_update_global_chat`

---



## TKT-061: Dead `BoltIcon` in `icons.js`

**Severity:** Low
**Status:** Resolved (2026-08-29 simplification pass — deleted)

### Description

Found 2026-08-27. `frontend/js/icons.js:84` `BoltIcon` is defined but never
imported/rendered anywhere else in the app.

### Plan

Delete it.

### Files

- `qiita_explore/frontend/js/icons.js`

---



## TKT-062: `AccountBar` Hand-Rolls Dropdown Logic Instead of Using `useDropdown`

**Severity:** Low
**Status:** Open

### Description

Found 2026-08-27. `frontend/js/auth.js:193-208` (`AccountBar`) hand-rolls its own `open`
state, `rootRef`, and mousedown/Escape-to-close `useEffect` — duplicating
`hooks/useDropdown.js` exactly. Per this repo's documented "Dropdown UI" pattern
(CLAUDE.md), every other dropdown (`ChatRowMenu`, `ProjectPickerDropdown`) already uses the
shared hook; `AccountBar` is the sole holdout (predates the `useDropdown` extraction in
`de6b6634`).

### Plan

Refactor `AccountBar` to use `useDropdown()`, dropping ~12 lines of duplicated state/effect
logic.

### Files

- `qiita_explore/frontend/js/auth.js :: AccountBar`
- `qiita_explore/frontend/js/hooks/useDropdown.js`

---



## TKT-063: Duplicated Inline-Rename Pattern (`ChatTitleEditor` / `MergePanelNameField`)

**Severity:** Low
**Status:** Open

### Description

Found 2026-08-27. `ChatTitleEditor` (`app_render.js:1-25`) and `MergePanelNameField`
(`merge_workspace.js:5-18`) both implement click-to-edit / Enter-to-save /
Escape-to-cancel text editing with identical `editing`/`val` state and `onKeyDown` shape.
`MergePanelNameField` inlines its own `apiPatch` call where `ChatTitleEditor` takes an
`onSave` prop.

### Plan

Extract one shared component (e.g. `InlineEditField`, in `utils.js` or `components.js`)
parameterized by `value`, an async `onSave` callback, and the wrapper/input className
pair. `MergePanelNameField`'s inline `apiPatch` call becomes the `onSave` prop it passes
in; both call sites use the shared component.

### Files

- New/shared component in `qiita_explore/frontend/js/utils.js` or `components.js`
- `qiita_explore/frontend/js/app_render.js :: ChatTitleEditor`
- `qiita_explore/frontend/js/merge_workspace.js :: MergePanelNameField`

---



## TKT-064: Duplicated Tree/Indent Provenance View Components in `merge_tree.js`

**Severity:** Low
**Status:** Open

### Description

Found 2026-08-27. `TreeChildren`/`TreeNode` (`merge_tree.js:43-151`) and
`IndentChildren`/`IndentNode` (`merge_tree.js:153-260`) are structurally identical — same
`flagsOpen`/`peekOpen`/`filesOpen` state, same job/BIOM-leaf/root/pass-through branching,
same label-collision logic — differing only in CSS class names and minor DOM nesting (the
tree view wraps nodes in an extra `.ao-tree-box` div that the indent view doesn't).

### Plan

Collapse into one component parameterized by a `variant: 'tree' | 'indent'` prop that
switches class names and wrapper nesting. Most involved item of this batch since the two
views' DOM structure isn't 100% identical (only behavior is) — verify visually in-browser
afterward (Merge Workspace → provenance tree, toggle "Tree"/"List", expand a job's flags,
expand a BIOM's files, view samples) to confirm both views still render identically to
before.

### Files

- `qiita_explore/frontend/js/merge_tree.js`

---



## TKT-065: Sidebar Chat Row JSX Copy-Pasted Four Times in `app_render.js`

**Severity:** Medium
**Status:** Open

### Description

Found 2026-08-29 (simplification survey). The sidebar chat-row block (inline-rename input,
title with double-click-to-rename, `ChatRowMenu`) is copy-pasted four times in
`app_render.js` (~lines 134-186, 193-245, 294-346, 351-403 — project active/archived,
global active/archived), ~53 lines each ≈ 212 lines total. The copies have already
drifted: copies 1-2 test `view.chatId === c.chat_id` for the active class while copies 3-4
also test `view.type === 'global-chat'`; and `onRemoveFromProject={() => {}}` in the
global copies is a dead no-op (`ChatRowMenu` only renders that item when
`currentProjectId` is truthy). Real deltas between copies are ~4 lines each: list source,
className variant, `saveRenameChat('proj'|'global')`, archive-vs-unarchive handler.

### Plan

Extract one `ChatSidebarRow` component (alongside `ChatRowMenu` in `components.js`) taking
`{chat, active, className, onOpen, onRename, menuProps}`; replace the four blocks with
short call sites. ~212 lines → ~100. Verify all four contexts in-browser: rename
(double-click), pin, archive/unarchive, move-to-project, delete.

### Files

- `qiita_explore/frontend/js/app_render.js`
- `qiita_explore/frontend/js/components.js`

---



## TKT-066: Duplicated Tool-Result Assembly in `agent_tools.py`

**Severity:** Low
**Status:** Open

### Description

Found 2026-08-29. Three separate duplications:
1. `_tool_get_project_study_report` (~:187-213) and `_tool_get_study_report` (~:315-332)
   are the same function — the project variant adds a 7-line allowed-ids gate and one
   kwarg; the 17-line try/except bodies are character-identical. Also
   `_tool_get_study_report`'s `scope`/`chat_id` params are never referenced in its body.
2. The `{"kind": "tool_call", ...}` ui-payload skeleton is hand-built five times
   (~:54-56, 177-183, 303-311, 359-364, 405-411).
3. All three search tools end with the same no-results/format-list tail, each repeating
   the bare `24_000` text-budget literal (~:171, 289, 399) — the only search budget not in
   `config.py`.

### Plan

Merge the report tools behind `_tool_get_study_report(args, *, report_tool_name=None,
allowed_ids=None)`; add one `_tool_payload(...)` builder; extract the shared search tail
and lift `24_000` into a named constant (in `config.py`, next to the other budgets).

### Files

- `qiita_explore/backend/helpers/agent_tools.py`
- `qiita_explore/backend/config.py`

---



## TKT-067: `global_chat_crud.py` Pinned/Archived Twin Should Mirror `_set_project_chat_flag`

**Severity:** Low
**Status:** Open

### Description

Found 2026-08-29. `set_global_chat_pinned` / `set_global_chat_archived`
(`store/global_chat_crud.py:134-163`) are 14 identical lines each, differing only in
`is_pinned`/`pinned_at` vs `is_archived`/`archived_at`. `store/crud.py:452-473` already
solved exactly this with `_set_project_chat_flag(..., flag_col=, at_col=, value=)` plus
two 3-line wrappers.

### Plan

Mirror the `_set_project_chat_flag` pattern in `global_chat_crud.py` (28 lines → ~18,
structurally consistent modules).

### Files

- `qiita_explore/backend/store/global_chat_crud.py`

---



## TKT-068: Four Route Sites Bypass `request_utils.pinned_payload()`

**Severity:** Low
**Status:** Open

### Description

Found 2026-08-29. `helpers/request_utils.py:47-56` defines `pinned_payload(chat_id, scope)`
so the pinned-ids list derives from one read, but four route sites rebuild the envelope
inline: `global_chat_routes.py:138-139` and `:196-197` (the latter does two DB reads —
`list_pinned_studies` + `list_pinned_study_meta` — where the helper does one), and
`chat_routes.py:155-156` and `:238-243`.

### Plan

Switch all four sites to `pinned_payload()`. Call-site cleanup only; no signature changes.

### Files

- `qiita_explore/backend/routes/chat_routes.py`
- `qiita_explore/backend/routes/global_chat_routes.py`

---



## TKT-069: Triplicated Pooled-Query Envelope in `sample_search.py`

**Severity:** Low
**Status:** Open

### Description

Found 2026-08-29. `_probe_exists`, `_probe_study_raw`, and `_score_sample_metadata_raw`
(`helpers/sample_search.py`, ~:94-180) each end with the same ~13-line envelope:
`pool.getconn()` → autocommit → execute → fetchone → `except: logger.exception; return
default` → `finally: putconn`. ~39 duplicated lines; the three differ only in return
coercion and default value.

### Plan

Extract one `_pooled_scalar(pool, sql, params, tag, default, coerce)` helper. Take care
with the differing coercions (`bool(row and row[0])` vs `int(row[0]) if ... else 0`).

### Files

- `qiita_explore/backend/helpers/sample_search.py`

---



## TKT-070: `start_barnacle.sh` / `run_agent_harness.sh` Share a 15-Line Identical Prologue

**Severity:** Low
**Status:** Open

### Description

Found 2026-08-29. Both scripts open with 15 byte-identical non-blank lines (shebang,
`set -euo pipefail`, SCRIPT_DIR, cd, `detect_env.sh` source, conda activate dance,
`QIITA_CONFIG_FP`/`QIITA_EXPERIMENT_DB_PATH`/`MERGE_RESULTS_DIR` exports, mkdir) — ~43% of
each file. Both files even carry comments acknowledging the duplication ("Same … as
start_barnacle.sh").

### Plan

Extend `detect_env.sh` (or add a sibling `activate_env.sh` sourced fragment) to cover
conda-activate + the three exports; both scripts collapse to ~8 unique lines each. Update
`docs/09-operations.md:25-28` and `docs/appendix-d-configuration.md:14` alongside.

### Files

- `qiita_explore/start_barnacle.sh`
- `qiita_explore/run_agent_harness.sh`
- `qiita_explore/detect_env.sh`

---



## TKT-071: `PrepsTable` / `ArtifactsTable` Twin Components

**Severity:** Low
**Status:** Open

### Description

Found 2026-08-29. `components.js:265-297` (`PrepsTable`) and `:300-338` (`ArtifactsTable`)
are structurally identical: same `expanded` state, same mount effect, same
loading/null/empty guard triple, same `slice(0, 20)` + show-more button. Only the loading
element, data key, empty message, and row renderer differ.

### Plan

One `ExpandableTable({rows, headers, renderRow, loading, onMount, emptyText, loadingEl})`
(~73 lines → ~45). Preserves the `onMount`/`detailReqRef` contract documented at
`docs/08-frontend.md:358` unchanged.

### Files

- `qiita_explore/frontend/js/components.js`

---



## TKT-072: `SLASH_COMMANDS` / `_PLUS_ACTIONS` Dual Registry + Third Copy in `completeSlash`

**Severity:** Low
**Status:** Open

### Description

Found 2026-08-29. The same four commands live in two parallel registries
(`components.js:604-609` `SLASH_COMMANDS`, `:681-686` `_PLUS_ACTIONS`) whose `insert`
values disagree (`/model` is `'/model'` in one, `null` in the other), and
"which commands run without an argument" is encoded a third time as a hardcoded
`item.cmd === '/systems' || item.cmd === '/model'` in `completeSlash`
(`app_state.js:~644`).

### Plan

One registry with a `runsImmediately: true` flag; `PlusMenu`, `SlashCommandMenu`, and
`completeSlash` all read it. Related: the `/deepsearch` prefix parsing in `sendMessage`
(`app_state.js:~718`) is in neither registry and thus undiscoverable — decide whether to
surface it or remove it while here (removal is a behavior change).

### Files

- `qiita_explore/frontend/js/components.js`
- `qiita_explore/frontend/js/app_state.js`

---



## TKT-073: Proj/Global Twin Logic in `app_state.js` (`sendMessage` Arms + 5 Function Pairs)

**Severity:** Low
**Status:** Open

### Description

Found 2026-08-29. Two related residues of proj/global duplication:
1. `sendMessage`'s project-chat and global-chat arms (~:757-812) are ~28 identical lines
   each; real deltas are `message: msg` vs `sendMsg`, `deep_search: true`, and which list
   `onDone` patches (`setOpenProject(...).chats` vs `setGlobalChats`).
2. Five twin function pairs (`setProjChatPinned`/`setGlobChatPinned`,
   `setProjChatArchived`/`setGlobChatArchived`, `moveProjChatToProject`/
   `moveGlobalChatToProject`, `toggleShowArchivedProj`/`toggleShowArchivedGlobal`,
   `unarchiveProjChat`/`unarchiveGlobalChat`, ~:282-413) differing only in which list
   state they update. The file already established the right pattern at `renameChatCore`
   (~:418), which takes the list-patcher as a callback.

### Plan

Apply the `renameChatCore` shape: one implementation per operation taking a
`patchChatList` callback; `sendMessage` computes `{bodyExtras, patchTitleInList}` from
`workView.type` and makes one `streamChat` call.

### Files

- `qiita_explore/frontend/js/app_state.js`

---

*Generated: 2026-05-19 | Updated: 2026-08-29*

---

## TKT-074: Naive `+s` Plural Expansion Adds Terms Subsumed by Substring ILIKE

**Severity:** Low
**Status:** Open

### Description

Found 2026-09-03 in the review of 2928129b/94db9b98. Every matcher downstream of
`expand_keyword_variants` is substring `ILIKE '%kw%'`, so a document containing
"guts" already contains "gut" — the `+s` variant can never add a match, only cost
(6 ILIKE comparisons per row per dead term in the main query, one JSONB scan per
probed study). The same applies to `"antibiotics"` sitting next to `"antibiotic"`
in `DOMAIN_SYNONYM_GROUPS`. Only the irregular map (mouse↔mice) adds recall. The
tiered rewrite kept the `+s` tier because it predates it; nothing depends on it.

### Plan

Drop the `+s` tier (keep `_IRREGULAR_VARIANTS`), remove subsumed group members,
add a test that no expanded term contains another expanded term as a substring.

### Files

- `qiita_explore/backend/services/study_service.py`
- `qiita_explore/backend/tests/test_relevance.py`

---

*Generated: 2026-09-03 | Updated: 2026-09-03*

---

## TKT-075: `build_keyword_lateral` Computes an Unused `aux_match` on the Browse Path

**Severity:** Low
**Status:** Open

### Description

Found 2026-09-03 in the review of 2928129b. The browse `/api/search` route passes
`relevance_keywords` (score-only; it brings its own custom WHERE), so
`_KEYWORD_MATCH_CONDITION` is never appended and `rel.aux_match` is never read —
yet the LATERAL unconditionally evaluates the `BOOL_OR` over `sp_pi.affiliation`
and `sp_lab.name` for every keyword on every scored row. Postgres *may* prune the
unused subquery output, but that is planner-internal behavior, not a contract.

### Plan

`build_keyword_lateral(keywords, include_aux=True)`; the score-only branch of
`search_studies_with_sql` passes `include_aux=False`.

### Files

- `qiita_explore/backend/services/study_service.py`

---

*Generated: 2026-09-03 | Updated: 2026-09-03*

---

## TKT-076: `reasoning` Events Are Dead — Dropped by the Dispatcher, Never Rendered

**Severity:** Low
**Status:** Open

### Description

Found 2026-09-03. `stream_agent` yields `{"type": "reasoning", "token": ...}` for
models that emit `reasoning_content`, but `stream_chat_turn`'s dispatcher has no
branch for it (nor did the pre-phase-1 route closures) and the frontend has never
handled a `reasoning` SSE event. The yield exists only for the dev harness. Either
render thinking (dispatcher branch + a collapsed "thinking" block in
`AgentMessageBubble`) or delete the yield and its `reasoning_parts` accounting.

### Plan

Decide render-or-remove; if render, the frontend needs an SSE handler and a
collapsed disclosure component, and `has_partial_output` in the retry gate must
keep counting reasoning as client-visible output.

### Files

- `qiita_explore/backend/helpers/agent.py`
- `qiita_explore/backend/helpers/chat_turn.py`
- `qiita_explore/frontend/js/app_state.js`, `components.js`

---

*Generated: 2026-09-03 | Updated: 2026-09-03*

---

## TKT-077: Turn-Log Lifecycle Lines Do Not Always Pair

**Severity:** Low
**Status:** Open

### Description

Found 2026-09-03 in the review of 1cff17df/94db9b98. `agent_turns.log` exists to
answer "where did this turn stop?" by pairing `turn_start` with a terminal event,
but: (1) `turn_start` is logged before the chat-existence check in
`stream_chat_turn`, so a message to a deleted chat leaves an orphan start;
(2) the pin-flow and samples-report branches never log `turn_start`, yet the
shared `except Exception`/`except GeneratorExit` handlers log `turn_error`/
`turn_abort` for them — orphan terminal lines; (3) on 2026-08-31 the Anthropic
`turn_ended_without_text` kwarg was renamed `stop=` → `finish=` to match the
OpenAI loop (no consumers existed yet; noted here for anyone grepping old files).

### Plan

Log `turn_start` after `append_user_message` returns a row id; give the pin/report
branches their own `turn_start` (with `kind=pin|report`) or suppress terminal
events for them; add a test that every logged turn has exactly one start and one
terminal event.

### Files

- `qiita_explore/backend/helpers/chat_turn.py`
- `qiita_explore/backend/tests/test_durable_turns.py`

---

*Generated: 2026-09-03 | Updated: 2026-09-03*

---

## TKT-078: Synonym Example Lists Live in Three Places With One-Way Provenance

**Severity:** Low
**Status:** Open

### Description

Found 2026-09-03. The gut/soil/FMT/antibiotic synonym examples exist in
`config.py` (system prompt), `helpers/agent_tool_schemas.py` (tool descriptions),
and `services/study_service.py :: DOMAIN_SYNONYM_GROUPS` (backend expansion). Only
the last is vetted for substring safety (≥ 3 chars, no "colon"→"colonization");
the prompt/schema lists steer the model to emit terms directly into
`match_keywords` with no such guard. The 94db9b98 review found "colon" removed
from the groups but still present in both prompt lists — this drift is the
mechanism. The three lists are deliberately not identical (the prompt lists
include recall-maximizing terms too broad for deterministic ILIKE), so "one feeds
the others" is not the fix; a single source with two views is.

### Plan

`services/synonyms.py` owning (a) the vetted groups and (b) the wider LLM-guidance
superset; `config.py` and `agent_tool_schemas.py` render their example strings
from it; `test_no_member_shorter_than_3_chars` and a substring-collision test
cover both views.

### Files

- `qiita_explore/backend/services/study_service.py`
- `qiita_explore/backend/config.py`
- `qiita_explore/backend/helpers/agent_tool_schemas.py`

---

*Generated: 2026-09-03 | Updated: 2026-09-03*

---

## TKT-079: Step Events Are Transient — Agent Bubbles Render Differently Live vs. After Reload

**Severity:** Low
**Status:** Open

### Description

Found 2026-09-03 in the review of 94db9b98. `stream_chat_turn` now forwards
`step_start`/`step_done` and `AgentMessageBubble` renders `m.steps`/`m.pendingStep`,
so context-prep, retry, and the round-limit `synthesis` notice appear above the
answer during the session. None of it is persisted into `ui_payload`, so the same
message renders without them after reload. The `synthesis` step also has no
`step_done` (closed by `done`), and the retry step's persisted label is the
progress verb "Retrying now". Steps have always been session-only in this app —
this ticket records the now-more-visible inconsistency rather than a regression.

### Plan

Either persist completed steps as a `{type: "step"}` segment in `ui_payload`
(so hydration renders them), or document steps as live-only and give the
`synthesis` notice a `step_done` once the synthesis call returns.

### Files

- `qiita_explore/backend/helpers/chat_turn.py`
- `qiita_explore/backend/helpers/agent.py`
- `qiita_explore/frontend/js/components.js`

---

## TKT-080: Local Search Index (FTS) for Browse + Agent Text Search

**Severity:** Medium
**Status:** Open

### Description

Browse and agent text search are leading-wildcard `ILIKE` scans over `qiita.study`
(TKT-024: 86 ms – 13.5 s). The indicated Postgres fix — `pg_trgm` GIN indexes — is an
upstream ask, because QiitaExplore's access to classic Qiita is read-only, and it has
not happened. The alternative this codebase *can* ship is a local search index: sync
study headers (title, alias, abstract, PI, affiliation, data types, year added, sample
count) into SQLite FTS5 (or a `search_documents` table in a Postgres we own), rank with
BM25 plus the existing field weights, and hydrate hits from Qiita by id. Sample-metadata
search stays on the bounded JSONB probes; a per-sample document index is a later step.
`docs/11-roadmap.md` already lists "maintain a local index" as the option that removes
the dependency at the cost of a second source of truth.

### Plan

1. `store/search_index.py`: FTS5 table + a sync job (full rebuild, hourly or on demand)
   fed by `_build_study_header_query()` rows.
2. `search_studies_with_sql` gains an index-backed path for `relevance_keywords` /
   `match_keywords` while the index is fresh; falls back to SQL when it is stale.
3. Re-run `tests/benchmarks/search_latency.py` / `concurrent_bench.py` before/after.

**Note (2026-10-01):** the browse UI now renders the text pass first and appends deep
matches later (see TKT-024), so the 2–15 s deep sample-metadata probe is off the path to
first paint. It still runs on the server for every browse search; an index remains the
real fix.

### Files

- `qiita_explore/backend/services/study_service.py`
- `qiita_explore/backend/store/` (new module)
- `qiita_explore/backend/routes/study_routes.py`, `helpers/agent_tools.py`

---

## TKT-081: Browse Search Follow-ups (ID-Boost Edge Cases, Filter-Only Paging)

**Severity:** Low
**Status:** Open

### Description

Loose ends from the 2026-09-12 browse relevance + facet-filter work:

- **Year-like integers in mixed queries.** `2019 cohort` now boosts public study 2019
  (+1000) to the top, because every bare integer is a study-ID candidate. A 1900–2100
  exemption *when other keywords are present* is the one-line fix if it bites; pure-ID
  queries should keep matching study 2019 exactly.
- **Filter-only browsing is capped.** Empty query + filters returns LIMIT 120 by sample
  count with no "show more" — the Browse grid has no pagination at all.
- **Each filter click with a text query re-runs the deep probe** (up to 500 studies).
  Filter-only clicks skip it (no terms to probe). The frontend drops stale responses
  behind a sequence counter but cannot cancel the server-side work.
- `app_state.js` (+17) and `app_render.js` (+4) grew again; both remain over the
  500-line cap (TKT-011 / TKT-036 / TKT-037). `qiita_fetch.py` sits at 485/500.

### Files

- `qiita_explore/backend/services/llm.py` (`browse_query_to_sql`)
- `qiita_explore/backend/routes/study_routes.py`
- `qiita_explore/frontend/js/app_state.js`, `qiita_explore/frontend/js/app_render.js`

---

## TKT-082: Artifact Path SQL Ignores `data_directory.subdirectory`

**Severity:** Medium
**Status:** Resolved (2026-10-09) for the path SQL; the `_abs` de-duplication below is still open

**Resolution:** both queries now build `mountpoint/artifact_id/filename` only when
`dd.subdirectory` is true (a SQL `CASE`), else `mountpoint/filename`. Graphs cached before
the fix carry no `paths_v` and are rebuilt (`helpers/study_detail.py`). Checked on barnacle
against the live DB and disk: 30 random public `subdirectory = false` files (the `raw_data`
mount) — old path exists 0/30, new 30/30; 30 `subdirectory = true` files unchanged (30/30).
Done now because the chat's `list_artifact_files` hands these paths to the model.

### Description

Found 2026-09-04 while adding the per-sample FASTQ manifest. `helpers/artifact_graph.py:109`
and `helpers/qiita_fetch.py:440` both hardcode
`dd.mountpoint || '/' || a.artifact_id || '/' || f.filepath`, unconditionally inserting the
artifact_id segment. Canonical Qiita (`qiita_db/util.py:706 _path_builder`) only does so
when `data_directory.subdirectory = true`. Live DB: 13 legacy `raw_data` per_sample_FASTQ
artifacts (+241 legacy `FASTQ`) have `subdirectory = false`, so the built path is wrong, e.g.
`/qmounts/qiita_data/raw_data/2214/360_SRR1561443.fastq.gz` (absent) vs
`/qmounts/qiita_data/raw_data/360_SRR1561443.fastq.gz` (exists). Four of these are in public
studies (artifacts 2516/study 1939, 2512/1998, 2451 and 2561/10251), so their per-file
download links 403 ("File not found on disk") today.

Related residue: `_abs()` / `QIITA_BASE_DATA_DIR` prefixing is copied four times
(`artifact_graph.py:18`, `qiita_fetch.py:457`, `biom_samples.py:12`, `merge_executor.py:83`).

### Plan

Select `dd.subdirectory` in both queries and branch in Python the way
`helpers/fastq_manifest.build_manifest_rows` does; collapse the four `_abs` copies onto
`artifact_graph._abs`.

### Files

- `qiita_explore/backend/helpers/artifact_graph.py`
- `qiita_explore/backend/helpers/qiita_fetch.py`
- `qiita_explore/backend/helpers/biom_samples.py`
- `qiita_explore/backend/helpers/merge_executor.py`

---

## TKT-083: Aggregated FASTQ Manifest — Duplicate Sample-IDs and Mixed Read Layouts

**Severity:** Low
**Status:** Superseded (2026-09-12)

Superseded by the sample-level CSV export (`GET /api/aggregations/<id>/export.csv`):
rows are per file and per data type (a sample in two preps is two legitimate rows)
and there is no QIIME2 header to get wrong, so neither problem below exists any more.

### Description

Added 2026-09-04 with the Sample Aggregation tab. `helpers/fastq_manifest.fetch_aggregate_manifest`
folds every `per_sample_FASTQ` artifact across every prep of every study in an aggregation into one
QIIME2 V2 manifest, with two deliberate simplifications:

1. A sample-id present in more than one artifact (the same sample in a 16S and a shotgun prep, or
   two raw artifacts on one prep) is emitted once — the first occurrence in ascending
   `(study_id, prep_template_id, artifact_id)` order wins; the rest are dropped with a
   `logging.warning` count. There is no per-prep/artifact selection in the UI.
2. If any artifact is paired-end the header is the paired one, so single-end rows carry an empty
   `reverse-absolute-filepath` cell. QIIME2's `PairedEndFastqManifestPhred33V2` import will reject
   those rows without hand-editing.

### Plan

If users hit either case: add an optional per-study prep/artifact picker to the aggregation detail
(mirroring `merge_workspace_studies.chosen_artifact_ids`), or emit one manifest per read layout.

### Files

- `qiita_explore/backend/helpers/fastq_manifest.py`
- `qiita_explore/backend/routes/aggregation_routes.py`
- `qiita_explore/frontend/js/aggregations.js`

---

## TKT-085: Per-Sample `FASTA_preprocessed` Artifacts Are Not Exported

**Severity:** Low
**Status:** Open

### Description

The aggregation CSV covers `per_sample_FASTQ` (raw_forward_seqs / raw_reverse_seqs) and
`FASTA` (raw_fasta) artifacts, matched to samples by `run_prefix`. Qiita also has 32
`FASTA_preprocessed` artifacts across 4 studies (SPAdes / cloudSPAdes assemblies, one
`preprocessed_fasta` per sample). None is public today, and their filenames are
`sample_id` stems in most artifacts but `run_prefix` in some, so the existing matcher
would miss them.

### Plan

When one goes public: add a sample_id-stem matcher alongside `build_manifest_rows`'
run_prefix matcher, widen `_WHERE_SEQ` to `FASTA_preprocessed` / `preprocessed_fasta`,
and emit `file_type = preprocessed_fasta`.

### Files

- `qiita_explore/backend/helpers/fastq_manifest.py`

---

## TKT-084: Aggregate CSV — O(samples × files) run_prefix Matching, No "Resolvable" Count

**Severity:** Medium
**Status:** Resolved (2026-09-13)

### Description

`helpers/fastq_manifest.build_manifest_rows` links samples to files by scanning the
artifact's file list for each sample's `run_prefix` (longest prefix first, each file
claimed once). That is O(samples × files) substring tests per artifact: a 41,600-sample prep
(study 10317) with ~83k FASTQ files is on the order of 10⁹ comparisons, so
`GET /api/aggregations/<id>/export.csv` on a fully selected AGP-sized study takes minutes
and holds a gthread worker for the duration. The sample-level UI makes such studies far
easier to add than the old study-level tab did. Two related gaps:

- `_STUDIES_FILES_SQL` loads every file row of up to 50 studies into memory before
  grouping (FASTA artifact 3220 alone is 5,090 rows).
- The tab shows "K selected samples" but cannot say how many will actually resolve to a
  file: preps with null/empty `run_prefix`, or more samples than distinct prefixes (prep
  1445: 6,346 samples, 5,090 distinct prefixes → ~1,250 can never resolve), silently
  produce fewer CSV rows than the badge suggests.

### Resolution (2026-09-13)

The premise was measured, not estimated, and turned out wrong: `build_manifest_rows`
matches within one *prep* — its own samples against its own files — never the whole
study at once. AGP's 41,600 samples are spread across 192 preps, and the largest single
prep has only 756 samples, so the quadratic term is bounded by prep size, not study
size. Measured live on barnacle: the files query for all of AGP returns 132,948 rows in
0.6 s, the 192 per-prep sample-list queries take 0.3 s, and the matcher over all 293
artifacts takes 0.7 s total. A fully selected AGP resolves 7,354 of 41,600 samples to a
file in under two seconds — no bucketing or pre-sorting was needed.

The "no resolvable count" gap is fixed directly: every sample-page row now carries
`fastq`/`fasta` availability (`helpers/fastq_manifest.summarize_sample_files`, cached in
`study_detail_cache.sample_files_json` — `helpers/fastq_manifest.get_sample_files`), the
sample table sorts files-first with an all/with-files/without-files filter and a
"K with files" count, and "Select all with files" checks exactly what the CSV export
can contain. See `docs/appendix-a-api-reference.md` (`api_aggregation_study_samples`,
`api_set_aggregation_samples`) and `docs/appendix-b-sqlite-schema.md`
(`table-study_detail_cache`).

**Residual, not worth fixing at today's scale:** `_STUDIES_FILES_SQL` still loads every
file row of up to 50 studies into memory before grouping. The measurements above show
this is fine for AGP-sized studies; revisit only if a study far larger is ever
aggregated.

**Caveat added by code review (2026-09-13):** the measurements above are all from AGP
(largest prep 756 samples); this ticket's own worst case, prep 1445 (6,346 samples ×
5,090 files, cited in the Description), was never separately measured before closing.
The "no resolvable count" fix also isn't complete end to end: the sample table's counts
mix a q-filtered `with_files` with an unfiltered `selected` total (no single number says
how many *checked* samples are exportable), so a selection of only file-less samples
still shows both download links enabled and opens a 404 JSON error on click rather than
disabling the buttons. See TKT-089 and TKT-090.

### Files

- `qiita_explore/backend/helpers/fastq_manifest.py`
- `qiita_explore/backend/routes/aggregation_routes.py`
- `qiita_explore/frontend/js/aggregation_detail.js`

---

## TKT-086: Sample-Availability Cache Poisons `study_detail_cache` for Other Readers

**Severity:** High
**Status:** Resolved (2026-09-24)

### Description

`helpers/fastq_manifest.py :: get_sample_files` (2026-09-13) caches its per-study
FASTQ/FASTA availability map in `study_detail_cache.sample_files_json`, using the same
COALESCE upsert as every other writer of that table. Two problems fall out of that
choice, both confirmed by code review:

1. **False cache hits.** `routes/study_routes.py:51-56` and `routes/project_routes.py:37-41`
   both branch on `if cached:` (row truthiness), not on whether the specific column they
   need is populated. `get_sample_files` can be the first writer ever for a study —
   inserting a row with `preps_json`/`artifacts_json` still `NULL`. Opening that study's
   modal, or adding it to a project, within the next 6 hours then reads `preps=[]`,
   `artifacts=[]` as a genuine cache hit; `study_routes.py` even persists `"[]"` back via
   COALESCE, making the empty result durable for the rest of the window.
2. **No real TTL for the new column.** `cached_at` is row-wide (`cached_at =
   excluded.cached_at`, unconditional). Any other writer touching the row (modal open,
   project enrichment, LLM context build) renews `cached_at` without recomputing
   `sample_files_json`, so a per-sample artifact that finishes processing after the map
   was first cached can show `—`/`—` indefinitely, well past the 6h the code's own
   docstring claims. Conversely, the aggregation route's own recompute on an expired row
   resurrects hours-old `preps_json`/`artifacts_json`/`artifact_graph_json` under a fresh
   `cached_at`.

See `docs/appendix-b-sqlite-schema.md` § "The COALESCE upsert pattern" (third limit) for
the general mechanism this exploits.

### Plan

Give the availability map its own table (e.g. `study_sample_files_cache(study_id,
sample_files_json, cached_at)`, same shape as `biom_sample_cache`) instead of a column on
`study_detail_cache`, so it has an independent TTL and cannot be mistaken for a
preps/artifacts hit. At minimum, `study_routes.py` and `project_routes.py` must key on
the specific column (`cached.get("preps_json") is not None`) rather than row truthiness.

### Resolution (2026-09-24)

Both parts of the plan, in commit `b256b69c`:

- The map lives in its own `study_sample_files_cache(study_id, sample_files_json,
  cached_at)` table with its own 6 h TTL (`store/cache.py :: _fresh`, shared with
  `study_detail_cache`), read and written only by `helpers/sample_files.get_sample_files`.
  It no longer creates or touches `study_detail_cache` rows; that table's
  `sample_files_json` column is unused.
- `study_routes.api_study_detail` and `project_routes._enrich_study_in_project` key on the
  `preps_json` column and treat `NULL` **and** `"[]"` as a miss. The second part heals
  rows already poisoned before the fix, since the modal had persisted `"[]"` into them; a
  public study always has a prep, so a real empty list costs at most one refetch.
- Pinned by `tests/test_aggregations.py :: test_study_detail_refetches_when_cached_row_has_no_preps`
  (both cases fail with the reader fix reverted) and
  `tests/test_sample_files.py :: test_computes_then_persists_to_own_table`.

### Files

- `qiita_explore/backend/helpers/fastq_manifest.py`
- `qiita_explore/backend/store/cache.py`
- `qiita_explore/backend/routes/study_routes.py`
- `qiita_explore/backend/routes/project_routes.py`

---

## TKT-087: "Select All With Files" Silently Clears the Rest of the Selection When Filtered

**Severity:** Medium
**Status:** Open

### Description

`PATCH .../samples` with `{"select": "with_files"}` always does `clear: True` (replace
semantics), and the frontend's "Select all with files" button (`aggregation_detail.js`)
always sends the current filter as `q`. Combined, checking the box while a filter is
typed replaces the *entire* selection with just the filtered with-files subset, silently
dropping every previously-checked sample outside the filter — with no confirmation, and
a tooltip ("Check exactly the samples the CSV can contain") that doesn't warn of this.

A related, smaller mismatch: the "Select matching (N)" button's `N` is the `show`-filtered
`total` from the last page response, but the action it triggers (`select: "matching"`)
adds every `q` match regardless of `show` — so with `show=without_files` set, the button
can read "Select matching (30)" and actually add 130.

### Failure scenario

5,000 AGP samples checked. User types "stool" (200 matches, 150 with files), clicks
"Select all with files" → selection replaced with those 150; the other 4,850 previously
checked samples are gone.

### Plan

Make `with_files` additive like `matching` (or require an explicit "replace" confirmation
before combining `clear` with a `q`-narrowed id list), and compute the "Select matching"
button's displayed count from the same `q`-only total that `matching` actually adds
(independent of `show`), or clearly label it as a `show`-scoped count if that's the
intended behavior.

### Files

- `qiita_explore/backend/routes/aggregation_routes.py`
- `qiita_explore/frontend/js/aggregation_detail.js`

---

## TKT-088: Bulk-Action Reload Can Overwrite a Concurrent Show/Filter Change

**Severity:** Low
**Status:** Open

### Description

`AggregationSampleTable.bulk()` awaits the PATCH, then reloads with the `q`/`show`
values captured in its own closure at click time. If the user changes `show` (or the
filter) while that PATCH is still in flight, the `[q, show]` effect fires its own
`load()` with a newer sequence number, but `bulk()`'s reload — issued after the effect's,
since it was waiting on the PATCH — can still resolve second and win, leaving the table
showing rows for the *old* `show` value while the newly-clicked segment button stays
highlighted as active.

### Plan

Have `bulk()` skip its own reload when its captured `(q, show)` no longer matches the
current state (or drop the reload entirely and rely on the `[q, show]` effect / a
patch-from-response-body update instead, consistent with the no-refresh pattern used
elsewhere).

### Files

- `qiita_explore/frontend/js/aggregation_detail.js`

---

## TKT-089: Samples Page Always Loads and Sorts the Full Sample-ID List in Python

**Severity:** Low
**Status:** Open

### Description

`GET .../samples` fetches every sample id of the study (up to 41,600 for AGP) on every
request — first page, each debounced filter keystroke, each Show toggle, each "Load
more" — builds a `files` membership check per id, and stable-sorts the whole list in
Python, on the premise (stated in the route's docstring) that SQL `LIMIT`/`OFFSET`
cannot express files-first ordering. That premise doesn't hold: a `LEFT JOIN
unnest(%s::text[]) ... ORDER BY (wf.sample_id IS NOT NULL) DESC, sample_id LIMIT %s
OFFSET %s`, with the with-files id list bound as a parameter, does the ordering,
filtering, and `with_files` count in one round trip. The current approach is fine at
today's sizes (~50 ms) but re-does full-study work on the hottest interactive path in the
tab, inside a gthread worker shared with SSE chat.

### Plan

If this becomes a bottleneck (larger studies, more concurrent tab users), push the
ordering into the SQL query instead of Python, keeping `fetch_samples_by_ids`'s shape for
the metadata columns.

### Files

- `qiita_explore/backend/routes/aggregation_routes.py`
- `qiita_explore/backend/helpers/study_samples.py`

---

## TKT-090: Sample-Table Toolbar Mixes Filtered/Unfiltered Scopes; No "Exportable Selected" Count

**Severity:** Low
**Status:** Partially resolved (2026-09-24)

### Description

The sample table's toolbar count line concatenates the unfiltered "`selected` of
`num_samples`" with the `q`-filtered `with_files` count, so the two halves of the same
sentence describe different scopes (e.g. "5,000 of 41,600 selected · 120 with files"
when the 120 is only among the current filter's matches, not the 5,000 selected).
Separately, nothing in the tab — toolbar, header, or the two download buttons — shows how
many of the *checked* samples actually resolve to a file, so a selection of only
file-less samples still renders both download links enabled; clicking one opens a new
tab with the 404 JSON error instead of a disabled control or a "0 exportable" hint.

A few smaller, lower-priority items surfaced by the same review, bundled here rather
than filed separately:

- `helpers/fastq_manifest.py :: compute_sample_files` is a one-line wrapper with exactly
  one caller (`get_sample_files`); could be inlined.
- `helpers/study_samples.py :: fetch_samples_by_ids` sorts rows into input order, but its
  only caller (`aggregation_routes.py`) immediately builds a `by_id` dict and iterates the
  page itself — the sort is dead work.
- The per-worker TTL-memo pattern is now hand-rolled three times (`_sample_files_memo`
  here, `_columns_cache` in `study_samples.py`, `_fetch_study_header_cached` in
  `qiita_fetch.py`) with no shared helper.
- Test coverage gaps: `select: "with_files"` combined with `q` (TKT-087's replace
  behavior) has no test; the samples route's `fields = {c: None}` fallback for an id
  Qiita returns no metadata row for is never exercised; nothing pins `with_files` staying
  constant across `show` values.

### Progress (2026-09-24)

The "exportable selected" half is done: `GET /api/aggregations/<id>/file-facets` returns
`exportable`, the number of checked samples with a file under the aggregation's saved
Data type / Processing filter. The tab's subtitle shows it, and both download links are
disabled with an explanation when it is `0`, so an empty selection no longer opens a 404
page. Still open: the toolbar's count line mixing the unfiltered `selected of
num_samples` with the `q`-filtered `with_files`, a per-card exportable count, and the
bundled cleanups below (the `compute_sample_files` wrapper is gone).

### Plan

Compute `with_files` (or a `selected_with_files` count) server-side per study, alongside
the existing `selected_by_study`/`get_sample_files`, so cards, header, toolbar, and the
download buttons can all derive from one number instead of the page-scoped, filter-scoped
one currently used only by the toolbar. Address the bundled minor items opportunistically
when next touching this file.

### Files

- `qiita_explore/frontend/js/aggregation_detail.js`
- `qiita_explore/backend/routes/aggregation_routes.py`
- `qiita_explore/backend/helpers/fastq_manifest.py`
- `qiita_explore/backend/helpers/study_samples.py`

---

## TKT-091: `run_prefix` Substring Matching May Over-Match on AGP

**Severity:** Medium
**Status:** Open

### Description

Measured on barnacle (2026-09-24) while building the Data type / Processing filter:
through `helpers/fastq_manifest.build_manifest_rows`, some AGP (10317) samples resolve to
files in **50–73 different metagenomic preps** (e.g. 7 samples in 57 preps, 7 in 73),
while most resolve to 1–13. Re-sequencing across a few lanes is expected; dozens of preps
for one sample is not. The matcher links a sample to a file when the sample's
`run_prefix` is a **substring** of the filename (longest prefix first, each file claimed
once, per artifact). A short or generic `run_prefix` can therefore claim an unrelated
sample's file in any prep where the true owner is absent, and those wrong paths would go
straight into the aggregation export.

### Plan

- For the handful of samples with >20 preps, list the matched filenames and their preps'
  `run_prefix` values and check by hand whether they are really the same sample.
- If they over-match, tighten the rule to a prefix match on the filename's basename
  followed by a separator (`_`, `.`), mirroring how Qiita builds per-sample filenames, and
  re-measure the with-files counts.

### Files

- `qiita_explore/backend/helpers/fastq_manifest.py` (`build_manifest_rows`, `_claim`)

---

## TKT-092: Export Per-Prep Demultiplexed Files for Studies With No Per-Sample File

**Severity:** Low
**Status:** Open (study 1889 is now covered through its raw `FASTQ` artifact, TKT-098; this ticket remains for studies with only `Demultiplexed`)

### Description

Decided with the user (2026-09-24, alongside the Data type scope-filtering work): the
aggregation export stays per-sample-file only for now, but a study can have samples that
are in scope for a data type (via `helpers/study_samples.prep_data_types`) yet resolve to
**no** file in either export. Measured on barnacle: studies 101, 1070 (16S) and 1889
(18S) have no `per_sample_FASTQ`/`FASTA` artifact at all — only `Demultiplexed` (one
`seqs.fna`/`seqs.fastq` per prep, all of that prep's samples concatenated together) and
`BIOM`. Checking such a study's samples currently just produces an empty export
(`exportable: 0`); the outline data-type chip (added in the same pass) tells the user why,
but there is no way to actually get their reads out through this tab.

### Plan

- Add a `Demultiplexed` branch to `helpers/fastq_manifest._study_groups` /
  `build_csv_rows` (or a separate path): for a checked sample with no per-sample file
  under the filter, emit one row pointing at its prep's `Demultiplexed` file, with a
  `file_type` like `demultiplexed` that makes clear every sample in that prep shares the
  same path.
- The CSV/xlsx `file_path_in_qmounts` column would then have **duplicate paths across
  many `sample_id` rows** for the same prep — document this loudly, since a naive
  pipeline that treats the export as "one file per sample" will silently process the
  same multiplexed file N times instead of splitting it.
- Decide whether this needs its own opt-in toggle (some users may not want multiplexed
  paths mixed into an otherwise one-row-per-sample export) or is implied by picking a
  prep-only data type in the filter.

### Files

- `qiita_explore/backend/helpers/fastq_manifest.py`
- `qiita_explore/backend/routes/aggregation_routes.py`
- `qiita_explore/frontend/js/aggregation_detail.js`

---

## TKT-093: A Failed Artifact-Graph Fetch Is Cached as an Empty Graph for 6 h

**Severity:** Medium
**Status:** Open

### Description

`helpers/artifact_graph.fetch_artifact_graph` returns `[]` on any exception, and
`helpers/study_detail._load` caches that as `artifact_graph_json = "[]"`. The staleness
check only looks at the first artifact/job node's keys, so an empty list passes. One
transient Postgres error therefore leaves the study with no processing graph in the
study view, the modal and the chat widgets until the 6 h cache expires. Found while
extracting the `/detail` assembly (2026-10-01); not fixed there, which was a pure move.

### Plan

- Treat a cached `"[]"` graph as a miss (a public study always has artifacts), and skip
  the write when the fetch returns `[]`.
- Test: a cached empty graph is re-fetched; an empty fetch result isn't stored.

### Files

- `qiita_explore/backend/helpers/study_detail.py`
- `qiita_explore/backend/helpers/artifact_graph.py`

---

## TKT-094: `show_study_samples` Can't Pre-Filter the List

**Severity:** Low
**Status:** Open

### Description

The chat's samples widget shows a prep's, a data type's, or the whole study's samples.
"Show me the stool samples of AGP" can't narrow the list itself: the tool has no `query`
argument, and the widget's filter box starts empty. The model can only point at the box.

### Plan

- Add `query` to `show_study_samples` (matched with `study_samples.matching_sample_ids`),
  carry it in the payload, and give `SamplesBrowser` an initial filter (or fetch the
  matching ids for the widget).

### Files

- `qiita_explore/backend/helpers/study_tools.py`, `helpers/agent_tool_schemas.py`
- `qiita_explore/frontend/js/chat_study_widgets.js`, `js/components.js`

---

## TKT-095: Chat Study Widgets Load Eagerly When a Long Chat Opens

**Severity:** Low
**Status:** Open

### Description

Every study widget in a chat fetches its data on mount, so opening a chat with many of
them fires one `/detail` (or samples) request per distinct study at once. That is cheap
when cached, but cold `/detail` costs seconds for big studies (AGP ~5 s).

### Plan

- Mount widget bodies when they scroll into view (IntersectionObserver), with a fixed
  placeholder height.

### Files

- `qiita_explore/frontend/js/chat_study_widgets.js`

---

## TKT-096: A Chat Aggregation's Undo Is Approximate After Hand Edits

**Severity:** Low
**Status:** Open

### Description

Each `add_to_chat_aggregation` result carries an undo record (was the study new; which
artifacts it added; the previous artifacts and filter). Undo replays that record: it removes
a new study, or drops the added artifacts' rows and restores the previous filter. The
record is a snapshot. If the user then edits the same study by hand in the tab (re-checks
rows, changes its filter) or adds to it again, an older Undo no longer reverses exactly
one step. The widget also forgets that it was undone after a reload, so Undo can be pressed
again (harmless: a removed study 404s, an extension removes nothing new).

### Plan

- Store undo records server-side with a sequence number per aggregation, and only allow
  undoing the latest unchanged step; persist "undone" so a reloaded widget shows it.

### Files

- `qiita_explore/backend/helpers/aggregation_tools.py`, `routes/aggregation_routes.py`
- `qiita_explore/frontend/js/chat_aggregate_widget.js`

---

---

## TKT-098: Raw Multiplexed `FASTQ` Artifacts Are Invisible to the Manifest and Aggregate Export

**Severity:** Medium (1136 studies, 460 public, have only a raw `FASTQ` artifact)
**Status:** Resolved 2026-09-29 — `FASTQ` artifacts join the availability map and exports via `fastq_manifest._resolve` / `build_multiplexed_rows` (files zipped into lanes by sorted name; one lane serves the whole prep, several lanes route by `run_prefix`). New `export.tsv` (Study id, Sample id, Prep type, Processing, R1, R2, barcodes file, barcode); CSV/xlsx gain `raw_barcodes` rows.

### Description

Found on barnacle (2026-09-29) while tracing AGP's
`758_Knight_AFG_16s_w_phiX_NoIndex_L001_R{1,2,3}_001.fastq.gz`. Study 10317, prep 1115 →
artifact 2947 has type **`FASTQ`**: a raw multiplexed upload with `raw_forward_seqs` (R1),
`raw_barcodes` (R2) and `raw_reverse_seqs` (R3) in `raw_data/` (subdirectory=false). All
449 of the prep's samples share `run_prefix = Knight_AFG_16s_w_phiX_NoIndex_L001`.
`helpers/fastq_manifest._WHERE_FASTQ` / `_WHERE_SEQ` accept only `per_sample_FASTQ` and
`FASTA`, so this artifact never reaches `build_manifest_rows`. Even if the filter allowed it,
`_claim` pops each file once, so only one of the 449 samples would get the path, and the
barcodes file would be dropped.

This is the raw-upload counterpart of TKT-092, which covers the post-split `Demultiplexed`
artifacts. Both hit the same problem: one file holds many samples.

### Plan

- Measure first. Count the studies whose only sequence artifact is `FASTQ` (and no
  `per_sample_FASTQ`/`FASTA`/`Demultiplexed`) to see whether this is worth handling apart
  from TKT-092.
- If it is, add it to the TKT-092 design as a prep-level row type (e.g. `file_type =
  multiplexed_fastq`). List R1/R2/R3 including `raw_barcodes`, and repeat the path for every
  sample in the prep. Do not claim-once.

### Files

- `qiita_explore/backend/helpers/fastq_manifest.py` (`_WHERE_FASTQ`, `_WHERE_SEQ`, `_claim`)

---

*Generated: 2026-09-03 | Updated: 2026-10-02*

---

---

## TKT-097: Follow-ups to Group by prep / per-row selection

Status 2026-09-30: the first two follow-ups originally listed here — a row's file paths / Processing / Artifact filters not scoped to its prep, and grouped `?sort=artifact` ranking by all of a sample's preps — are **done**: a row is now one `(sample, artifact)` pair and the artifact fixes its prep (`helpers/aggregation_rows.py`, `study_samples.artifact_preps`).

Still open:
- "Select whole prep" checkbox on the group header rows (per-row selection already lets a single prep + artifact be isolated, one row at a time).
- A saved per-study **Prep** picker next to Artifact (narrows the table, counts and export by prep), now cheap because `artifact_preps` maps artifact → prep.
- Artifacts that appear in Qiita after a study is added are not auto-checked (selection rows are written when the study is added); "Select all" picks them up. Consider flagging a study whose `file_rows` snapshot is stale.

---

## TKT-099: Between-Turn Compaction Estimates Tokens Too Optimistically

**Severity:** Low
**Status:** Open

### Description

`prepare_history` decides when to compact by estimating tokens as characters ÷ 3.5
(`config.CHARS_PER_TOKEN`). Sample-metadata text (IDs, numbers, short field values) takes
more tokens per character than prose, so a chat with pinned reports can pass the window
while the estimate still says it fits. The turn then relies on the in-turn overflow retry
(`helpers/context_fit.py`: compact, then retry once), which costs one rejected request and
one extra summarization call.

### Plan

- The context bar now records the provider's real input-token count for each request
  (`context_usage.measured`, saved on the chat). Use that request's chars-per-token ratio,
  or a running per-chat ratio, in `_history_budget_chars` instead of the fixed 3.5.
- Or count tokens with the provider's tokenizer for the study-context block only.

### Files

- `qiita_explore/backend/helpers/chat_history.py` (`_history_budget_chars`)
- `qiita_explore/backend/helpers/context_usage.py`, `config.py` (`CHARS_PER_TOKEN`)

---

## TKT-100: QiitaExplore Reads Every bcrypt Hash in `qiita.qiita_user`

**Severity:** Medium
**Status:** Open

### Description

Since the classic-Qiita login (2026-10-12), `helpers/qiita_accounts.py :: fetch_account` reads
`qiita.qiita_user.password` (the bcrypt hash) for every login and every 5-minute session
re-check, and compares it in Python. To do that, QiitaExplore's read-only Postgres role
(`d4sharma`, credentials in `QIITA_CONFIG_FP` on barnacle) can `SELECT` the whole table — every
account's hash, admins included. Anyone who obtains those credentials, or code running as the
backend, can copy all hashes and crack them offline. The role had that access before; now it is
exercised routinely.

### Plan

- Ask the Qiita DB admins for a `SECURITY DEFINER` function, e.g.
  `qiita.verify_login(email text, password text)`, owned by a role that can read `qiita_user`,
  returning only what QiitaExplore needs: whether the password matches, the canonical email,
  `user_level_id` / level name, and a fingerprint that changes when the password changes (for the
  re-check in `helpers/auth_middleware.py :: _still_valid`, e.g. `sha256(password)`).
  Then revoke QiitaExplore's `SELECT` on `qiita_user.password` (column-level) and grant
  `EXECUTE` on the function.
- Before relying on it, confirm `pgcrypto`'s `crypt()` matches classic Qiita's check for its
  `$2b$` hashes, including the 72-byte truncation (`qiita_db/util.py :: hash_password`).
- The password would then reach Postgres: make sure the server doesn't log statement
  parameters (`log_statement`, `log_min_duration_statement` with parameters) for that call.
- Keep QiitaExplore's own limits; the function moves the hash, not the guessing problem.

### Files

- `qiita_explore/backend/helpers/qiita_accounts.py` (`_ACCOUNT_SQL`, `fetch_account`, `check_password`, `password_fingerprint`)
- `qiita_explore/backend/helpers/auth_middleware.py` (`_still_valid`)
- `docs/02-authentication.md` § "Threat model, stated plainly"

---

## TKT-101: Upstream (Classic Qiita): Password Grant Tokens for Unverified Accounts; `/qiita_db/user/<id>/data/` Returns Password Hashes

**Severity:** Upstream — informational for QiitaExplore (it uses neither); possibly serious for classic Qiita, see below
**Status:** Open — to report to the Qiita maintainers

### Description

Found 2026-10-12 while designing the classic-Qiita login, and checked against a local checkout
of classic Qiita (`~/Documents/GitHub/qiita`, `2ba8180b`, 2026-02-11). Not verified against the
deployed qiita.ucsd.edu.

1. **OAuth2 password grant.** `qiita_db/handlers/oauth2.py :: validate_resource_owner`
   (`:281-321`) calls `qdb.user.User.login` and treats only the exceptions it catches as
   failure. But `User.login` (`qiita_db/user.py:108`) **returns `False`** for `user_level_id`
   5 (unverified) — and does so *before* checking the password (`:150-152`). So for an
   unverified account, the grant issues a token for any well-formed password, provided the
   `client_id` is one registered for the password grant (`client_secret IS NULL`). The web
   login handler checks the return value; the grant doesn't.
2. **Password hashes over the API.** `qiita_db/handlers/user.py :: UserInfoDBHandler.get`
   (route `/qiita_db/user/(.*)/data/`, `qiita_pet/webserver.py:238`) returns
   `"password": user.password` — the bcrypt hash — to any caller with a valid OAuth token
   (`authenticate_oauth` checks only that the token exists).

Together, if both endpoints are reachable, an unverified account could obtain a token and read
any user's hash. QiitaExplore uses neither endpoint (it reads `qiita.qiita_user` directly, and
refuses unverified accounts after the password check).

### Plan

- Report both to the classic-Qiita maintainers: `validate_resource_owner` should treat a falsy
  `User.login` result as failure; `UserInfoDBHandler` should not return the hash (or should be
  restricted to admin clients).
- Nothing to change in QiitaExplore.

### Files

- Upstream: `qiita_db/handlers/oauth2.py`, `qiita_db/user.py`, `qiita_db/handlers/user.py`, `qiita_pet/webserver.py`
- `docs/02-authentication.md` § "Threat model, stated plainly"

---

## TKT-102: Per-User Anthropic API Keys (Follow-up to TKT-042)

**Severity:** Low
**Status:** Open

### Description

TKT-042 was closed by removing `POST /api/settings`: the Claude models now run on one key set on
the server (`ANTHROPIC_API_KEY`, or a key already in `meta.anthropic_api_key`), billed for every
user, and users can't bring their own. Dhruv (2026-10-12): "remove anthropic key for now from
the frontend — will deal with it later."

### Plan

- A `user_settings(user_id, key, value)` table (PK `(user_id, key)`), as TKT-042 originally
  planned; `get_setting` / a new setter take a required `user_id`.
- Encrypt the stored key at rest, or at minimum never return it; only report `key_set`.
- Thread `g.user_id` into `config.py :: get_client` for Anthropic models; decide whether the
  server key stays as a fallback (and who pays for it).
- Restore a key prompt in `ModelPickerCard`, scoped to the user.
- Tests: user A's key is invisible to B; B setting one doesn't disturb A's; a stale shared
  `meta.anthropic_api_key` no longer wins.

### Files

- `qiita_explore/backend/routes/study_routes.py` (`api_get_settings`)
- `qiita_explore/backend/store/crud.py` (`get_setting`), `store/db.py`
- `qiita_explore/backend/config.py` (`get_client`)
- `qiita_explore/frontend/js/components.js` (`ModelPickerCard`), `app_state.js`

---

## TKT-103: Main Qiita Pool Has No `statement_timeout`

**Severity:** Medium
**Status:** Open

### Description

`helpers/pg_pool.py :: get_pool` got `connect_timeout=5` and TCP keepalives on 2026-10-12, so a
silent Postgres can no longer pin request threads on connect. It still has no
`statement_timeout`: a slow query holds its request thread (one of 8 per deployment) for as long
as Postgres takes. Login's own account pool has a 5 s timeout and a circuit breaker, but login
shares request threads with everything else.

### Plan

- Measure the slowest legitimate queries on the shared pool first (study detail, full sample
  metadata for large studies like AGP, browse search with filters) — `[timing]` / `[sql]` log
  lines, or `pg_stat_statements` if the DB admins can share it.
- Then set a value comfortably above them via `options="-c statement_timeout=…"` on the pool,
  and make sure callers turn the resulting `QueryCanceled` into an error rather than empty data
  (`qiita_fetch :: _qiita_fetch` swallows exceptions today).

### Files

- `qiita_explore/backend/helpers/pg_pool.py` (`get_pool`)
- `qiita_explore/backend/helpers/qiita_fetch.py` (`_qiita_fetch`)

---

## TKT-104: No Per-User Quotas on the Shared LLMs and the Merge Executor

**Severity:** Medium
**Status:** Open

### Description

Since 2026-10-12 every verified classic-Qiita account can log in, and anyone can create and
verify one. Every signed-in user can drive the shared LLMs (NRP-Nautilus, and the Anthropic key
when configured) through the chat stream endpoints, and submit merge jobs that run in-process on
barnacle (`helpers/merge_executor.py`, `_bg_executor`). Nothing limits how much one user does:
no per-user request or token budget, no cap on concurrent streams or queued merge jobs. One user
can run up the Anthropic bill or occupy the 8 request threads.

### Plan

- Per-user limits on chat turns (per hour/day) and concurrent streams, checked in the two
  stream routes before the agent loop starts; a clear 429 message in the chat.
- Per-user cap on pending/running merge jobs.
- Optionally an allowlist of user levels for the Anthropic models.
- Log per-user usage so limits can be set from data.

### Files

- `qiita_explore/backend/routes/chat_routes.py`, `routes/global_chat_routes.py`
- `qiita_explore/backend/routes/merge_routes.py` (`submit_merge_job`), `helpers/merge_executor.py`

---

## TKT-105: Private Preps' Metadata and Sample Membership Still Visible

**Severity:** High (was rated Low: "no files are exposed" was wrong — file ids leaked, see below)
**Status:** Resolved (2026-10-27)

### Description

TKT-043 limited artifact files, sample lists from BIOMs, and FASTQ/aggregation paths to public
artifacts. Prep-level data is not filtered the same way: for a public study,
`GET /api/studies/<id>/sample-preps`, `GET /api/studies/<id>/preps/<prep_id>/samples` and the
`preps` list in `GET /api/studies/<id>/detail` still show the metadata and sample membership of
preps whose artifacts are all non-public. No files or paths are exposed.

### Plan

- Decide what "private prep" means for QiitaExplore (e.g. a prep with no public artifact) and
  filter those preps out of the three responses, reading visibility live as
  `qiita_fetch.py :: public_artifact_ids` does.
- Tests alongside `tests/test_artifact_access.py`.

### Report (2026-10-27)

A researcher with a plain Qiita `user` account (not owner of, nor shared on, study 10317 — checked
read-only on barnacle) used chat e745963a to list AGP's metagenomic preps (sandboxed prep 19306
among them), open its processing graph, export its 96 samples' metadata, and get the file ids of
sandboxed artifact 229733 from `list_artifact_files` — which printed `filepath_id` for non-public
artifacts (and `test_study_tools.py` asserted it). The chat tools read the cached, unfiltered graph through
`study_detail.load_preps_and_graph`; TKT-043's stripping happened only in `get_study_detail`.

### Resolution

QiitaExplore shows what Qiita shows a user who doesn't own the study (Qiita's
`study_prep_get_req` skips non-public preps for non-editors; `get_network_nodes_edges` drops
non-public artifacts). A prep is shown when it has a public artifact — Qiita sets visibility on a
whole processing network, and on all 9,180 Qiita preps "root artifact public" and "any artifact
public" agree. Visibility is read live; the caches keep everything:

- `qiita_fetch.py :: public_prep_ids` (live, fails closed), next to `public_artifact_ids`.
- `study_detail.py :: _load` → `_public_only`: preps, artifacts, graph artifact nodes and the job
  nodes that lead to a kept artifact. Feeds `/detail` and the chat's `get_study_preps`,
  `get_prep_graph`, `list_artifact_files`, `export_table` (files). A non-public id answers like a
  missing one. `get_study_detail` no longer writes its (now filtered) lists back to the cache.
- `study_samples.py :: prep_membership`, `artifact_preps`: same live sets, after the 1 h memo —
  `/sample-preps`, `/preps/<id>/samples`, `samples[].prep_ids`, `show_study_samples`,
  `get_sample_metadata`, `export_table` (samples; stored exports rebuild empty), aggregations.
- `qiita_fetch.py :: _public_prep_exists` in `_STUDY_COUNT_COLUMNS` (card `num_preps` /
  `data_types`), `browse_filters._DATA_TYPE_FACET_SQL` and `study_service.build_data_type_filter`.
  Measured on real Qiita: browse 10 → 28 ms, Metagenomic search 56 → 99 ms (114 → 96 studies),
  facet 42 → 82 ms (6 h cache).
- `workspace_studies.py :: enrich_study_in_project` stores only public preps. Rows enriched
  before the fix held every prep in `preps_json` — served raw by `GET /api/projects/<id>` and
  read into the workspace chat's context — so `store/db.py :: _clear_workspace_preps_v1` clears
  it once at startup (meta key `workspace_public_preps_v1`). Those rows' `num_preps` /
  `data_types` stay stale until the workspace's refresh (enrich-all) re-enriches them.
- `fastq_manifest.py :: _COUNT_SQL` (the aggregation card's sequence-artifact count) joins
  public artifacts only. Snapshots taken before the fix (aggregation / merge-workspace study
  rows' counts) keep their old numbers.
- Same change, related gap: `artifact_routes.py :: _resolve_artifact_file` refuses a public
  **raw** artifact (Qiita's `RAW_DATA_ARTIFACT_TYPE`) unless `qiita.study.public_raw_download`
  (`qiita_fetch.py :: raw_download_allowed`) — Qiita serves those only to owners and shared users
  otherwise. 491 public studies / 1,325 public raw artifacts had the flag off (2026-10-27).

Verified read-only against real Qiita on barnacle (study 10317: 263 preps, 3,241 artifact nodes all
public, prep 19306 / artifact 229733 answer "no prep or artifact", prep-19306 export 0 rows, card
263 preps; raw download refused for study 396). Tests: `test_artifact_access.py`,
`test_study_samples.py`, `test_export_tools.py`, `test_study_tools.py`.

Not undone, and Dhruv's call: chat e745963a's stored messages (replayed into that chat's model
history) still hold the prep and file ids, and any `export_table` export with source `rows`
made before the fix is stored verbatim (`samples` / `files` exports rebuild at download and are
clean). Raw *paths*: TKT-106.

### Files

- `qiita_explore/backend/helpers/qiita_fetch.py`, `helpers/study_detail.py`, `helpers/study_samples.py`,
  `helpers/study_tools.py`, `helpers/workspace_studies.py`, `helpers/fastq_manifest.py`,
  `routes/artifact_routes.py`, `services/study_service.py`, `services/browse_filters.py`, `store/db.py`

---

## TKT-106: FASTQ Manifest and Aggregation Export List Raw Paths Regardless of `public_raw_download`

**Severity:** Low
**Status:** Open

### Description

TKT-105 made the file download route honor Qiita's `public_raw_download` for raw artifacts. Every
other place still lists barnacle paths of public raw files in studies with the flag off (491
studies, 1,325 artifacts on 2026-10-27): the `/detail` graph's `filepaths[].full_path` (study
modal), the chat's `list_artifact_files` and `export_table` (source `files`), the FASTQ manifest
(`GET /api/artifacts/<id>/fastq-manifest`), and the Sample Aggregation export, file map and
`page_files`. They give paths, not file contents — reading one needs access to barnacle's
filesystem — but they disagree with Qiita's rule. The study modal also still offers a download
link for those files, which now answers 403.

### Plan

- Decide whether a path counts as access (is qmounts readable to the people who use the
  manifest?). If it does, apply `qiita_fetch.raw_download_allowed` / `RAW_ARTIFACT_TYPES` in
  `study_detail._public_only` (strip raw `filepaths`) and join `qiita.study.public_raw_download`
  into `fastq_manifest._FILES_FROM` for raw types. Either way, hide the download link for files
  the route refuses.

### Files

- `qiita_explore/backend/helpers/fastq_manifest.py` (`_FILES_FROM`), `helpers/study_detail.py`,
  `helpers/study_tools.py`, `helpers/export_tools.py`, `routes/artifact_routes.py`
  (`fastq-manifest`), `routes/aggregation_routes.py` (export), `frontend/js/merge_artifacts.js` (`FileLink`)

---

## TKT-107: QiitaExplore Reads a March 2026 Copy of Qiita's Database

**Severity:** High
**Status:** Open

### Description

The Qiita database QiitaExplore reads is a copy taken around 2026-03-13, not live Qiita: studies,
preps and artifacts created since then are missing (e.g. study 16583 opens on Qiita but not here),
and everything QiitaExplore reads from Qiita reflects that copy. Details were shared privately.

### Plan

- Ask Antonio for read-only access to live Qiita's database, or a replica kept current, and point
  `qiita_config` at it. Nothing in QiitaExplore needs to change for its reads to become live.

---

## TKT-109: Study-Header Memo Caches Misses, Including Transient Errors, for an Hour

**Severity:** Medium
**Status:** Open

### Description

Found 2026-12-14 during the docs sweep. `helpers/qiita_fetch.py :: _fetch_study_header_cached`
memoizes `None` for a study it couldn't read, for the full 1 h TTL, per worker. `_qiita_fetch`
turns a Postgres error into an empty result, so one transient database failure makes a public study
read as "not found or not public" to pins, reports and the study/workspace tools on that worker for
up to an hour.

### Plan

- Don't memoize a result that came from an exception path (or memoize misses for seconds, not an
  hour). Add a unit test: a failing read followed by a good read returns the header.

### Files

- `qiita_explore/backend/helpers/qiita_fetch.py` (`_fetch_study_header_cached`, `_qiita_fetch`)

---

## TKT-110: No-Refresh Gaps in the Chat Sidebar

**Severity:** Low
**Status:** Open

### Description

Found 2026-12-14. A few sidebar mutations don't patch local state the way the no-refresh rule
requires (`frontend/js/app_state.js`):

- `removeChatFromProject` never adds the returned chat to `globalChats` (which load only on
  mount), so the chat disappears from both lists until a reload.
- `moveGlobalChatToProject` into the currently open project doesn't add the chat to
  `openProject.chats`.
- A project chat created on first send (`ensureChatId` → `createProjChatAndSeed`) only seeds
  `chatCache`; it never reaches `openProject.chats` until the project is reopened.
- The "Select a chat" placeholder in `app_render.js` can never render (its condition requires
  `!isChat`, which is false for every project-chat view), so a project view with no chat shows the
  composer instead.

### Plan

- Patch `globalChats` / `openProject.chats` from each response body; fix or remove the placeholder
  condition. Verify each path in the browser.

### Files

- `qiita_explore/frontend/js/app_state.js`, `qiita_explore/frontend/js/app_render.js`

---

## TKT-111: Moving a Chat Drops Its Tool Transcript and Compaction State

**Severity:** Low
**Status:** Open

### Description

Found 2026-12-14. `store/chat_move.py` copies messages without `model_transcript` and doesn't
carry `compaction_summary`, `compacted_through_id` or `context_usage` to the new chat. A moved
chat loses its replayable tool exchanges and starts compaction over.

### Plan

- Copy `model_transcript` with each message and carry the compaction columns (remapping
  `compacted_through_id` to the new message ids). Extend the `chat_move` tests.

### Files

- `qiita_explore/backend/store/chat_move.py`, `qiita_explore/backend/tests/` (chat-move tests)

---

## TKT-112: `search_by_sample` Is Outside the Per-Message Search Budget

**Severity:** Low
**Status:** Open

### Description

Found 2026-12-14. `SEARCH_CALLS_PER_MESSAGE` (5) counts only `search_studies` and
`search_project_studies` (`helpers/agent.py`). `search_by_sample`, which fans out over up to 200
studies' sample tables, can be called in every round, so one turn can run up to 7 such fan-outs.

### Plan

- Count `search_by_sample` against the budget (or give it its own small budget). Extend
  `tests/agent/test_search_budget.py`.

### Files

- `qiita_explore/backend/helpers/agent.py`, `qiita_explore/backend/config.py`

---

## TKT-113: An Unset `QIITA_CONFIG_FP` Silently Falls Back to the Test Config

**Severity:** Low
**Status:** Open

### Description

Found 2026-12-14. When `QIITA_CONFIG_FP` is unset, `qiita_core/configuration_manager.py` catches
the `KeyError` and loads `support_files/config_test.cfg` (`localhost` / `qiita_test`) instead of
failing. `start_barnacle.sh` always exports it, so production is unaffected, but running `run.py`
or a script by hand points at a test database without any error.

### Plan

- Fail loudly (or at least log a warning) when the variable is unset outside tests.

### Files

- `qiita_core/configuration_manager.py`

---

## TKT-114: Split `style.css` (1980 lines, over the 750-line cap)

**Severity:** Low
**Status:** Open

### Description

Found 2026-12-14. `qiita_explore/frontend/style.css` is 1980 lines, well over the 750-line cap in
CLAUDE.md. Feature styles already live in their own files (`browse_filters.css`,
`aggregations.css`, `chat_widgets.css`, …); the rest is still in one sheet.

### Plan

- Move feature sections into their own files alongside the existing ones, keeping the cascade
  order in `index.html`.

### Files

- `qiita_explore/frontend/style.css`, `qiita_explore/frontend/index.html`
