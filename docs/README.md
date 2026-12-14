# QiitaExplore — Technical Documentation

This set documents QiitaExplore **as built**: how each part works, why it is shaped that way, and what is known to be wrong with it.

It is written to be accurate rather than flattering. Known defects are documented in the chapter where they live, and indexed in [`11-roadmap.md`](11-roadmap.md).

---

## Where to start

**New contributor** → [`00`](00-orientation.md) orientation · [`01`](01-architecture.md) architecture · [`08`](08-frontend.md) frontend · [`04`](04-search.md) search

Start with orientation even if you are in a hurry. It establishes the two-Qiitas distinction, and nearly every confusing thing in this codebase traces back to it.

**Operator** → [`09`](09-operations.md) operations · [`01`](01-architecture.md) architecture · [`appendix-d`](appendix-d-configuration.md) configuration

**Working on chat or the agent** → [`05`](05-agent.md) agent · [`06`](06-streaming-and-chat.md) streaming · [`appendix-c`](appendix-c-agent-tools-and-sse.md) tools and SSE

Read the dual-authoring section of `06` before changing anything in the streaming path. It is the one contract here that is authored twice and has no test guarding it.

**Platform migration** → [`00`](00-orientation.md) orientation · [`03`](03-data-access-and-caching.md) data access · [`11`](11-roadmap.md) roadmap

**Security review** → [`02`](02-authentication.md) authentication, in full. Its closing section states what the design does and does not defend against.

---

## File map

### Narrative

| File | Covers |
|---|---|
| [`00-orientation.md`](00-orientation.md) | What the system is · **the two Qiitas** · glossary |
| [`01-architecture.md`](01-architecture.md) | Topology · request lifecycle · per-worker state · the three PostgreSQL paths |
| [`02-authentication.md`](02-authentication.md) | Two logins (classic Qiita, qiita-miint) · one account per email · brute-force limits · sessions · CSRF · tenancy · threat model |
| [`03-data-access-and-caching.md`](03-data-access-and-caching.md) | Reading classic Qiita · three cache layers · context budgeting |
| [`04-search.md`](04-search.md) | Three search paths · the SQL builder · per-study JSONB probes |
| [`05-agent.md`](05-agent.md) | The tool loop · the search budget · the tools |
| [`06-streaming-and-chat.md`](06-streaming-and-chat.md) | SSE protocol · segments · **the dual-authoring hazard** |
| [`07-merge-and-biom.md`](07-merge-and-biom.md) | Merge workspaces · artifact graphs · jobs · two known defects |
| [`08-frontend.md`](08-frontend.md) | No-build-step React · the mega-hook · routing that isn't |
| [`09-operations.md`](09-operations.md) | Running it · failure modes · capacity |
| [`10-testing.md`](10-testing.md) | Test tiers · parity testing · coverage gaps |
| [`11-roadmap.md`](11-roadmap.md) | Platform migration · two blockers · known-debt index |

### Reference

| File | Covers |
|---|---|
| [`appendix-a-api-reference.md`](appendix-a-api-reference.md) | The HTTP endpoints (76 routes) |
| [`appendix-b-sqlite-schema.md`](appendix-b-sqlite-schema.md) | All 22 tables · 15 indexes · migrations · the login limiter's 3 tables |
| [`appendix-c-agent-tools-and-sse.md`](appendix-c-agent-tools-and-sse.md) | Tool schemas (17 in global chat, 16 in project chat) · 10 SSE events · the `ui_payload` shape |
| [`appendix-d-configuration.md`](appendix-d-configuration.md) | Every environment variable · model roster · tunables |

---

## Relationship to the other docs in this repo

| Document | Still owns | Note |
|---|---|---|
| [`README.md`](../README.md) | Product framing, screenshots, quick start | **Thin on architecture.** Predates authentication: apart from the login variables in its quick start, it doesn't describe the login/session system. Where it disagrees with this set, this set is current. |
| [`INSTALL.md`](../INSTALL.md) | First-time setup — conda, pip, config file | [`09-operations.md`](09-operations.md) covers running and diagnosing, never setup. |
| [`CLAUDE.md`](../CLAUDE.md) | Development conventions, the 750-line cap, ticket policy | Its architecture table is a summary; the full model roster is in [`appendix-d`](appendix-d-configuration.md). |
| [`TICKETS/tickets.md`](../TICKETS/tickets.md) | Full ticket bodies | These docs cite `TKT-0NN` and a one-line impact. Never restated here. |

---

## Conventions

**Citations name symbols, not lines.**

```
backend/helpers/agent.py :: stream_agent
frontend/js/app_state.js :: applyStreamDone
nginx.conf (the `proxy_buffering off` block)
```

Paths are relative to `qiita_explore/`. Line numbers are omitted deliberately — they go stale on the first reformat, and a symbol name survives edits that move it.

**Enumerable sets live in exactly one place — an appendix.** Endpoints, tables, tool schemas, SSE events, environment variables. Narrative chapters reference members by name and link to the anchor; they never re-enumerate. Anchors are stable identifiers rather than prose headings: `#search_studies`, `#api_auth_login`, `#table-auth_sessions`, `#event-segment_tool_call`.

**Current state and future work are kept apart.** Anything not shipped is confined to [`11-roadmap.md`](11-roadmap.md) or marked in place. Stubs are described as stubs, never as what they will one day do.

**Numbers are measured or absent.** The only performance figures cited are TKT-024's benchmarked 86 ms – 13.5 s range, a 2026-12-12 re-run of the same 15 queries, and the outputs of `backend/tests/benchmarks/`. The re-run called `/api/search` in-process on barnacle against real Qiita data: the fast pass had a p50 of 1.1 s (range 0.22–15.3 s) and the deep pass a p50 of 21.5 s (16.4–31.0 s). Most fast-pass time is the sample-metadata re-rank; the text SQL alone took 73–227 ms. Nothing is estimated.

**Uncertainty is marked.** Where something was not verified — the nginx gzip/SSE interaction in [`09`](09-operations.md) is the current example — it carries an explicit *Unverified* callout rather than a confident sentence.

---

## Maintaining this

The claims most likely to rot, and how to check them:

| Claim | Check |
|---|---|
| 76 routes in 9 modules | `grep -c "@app.route" backend/routes/*.py` |
| 22 tables and 15 indexes in the main DB; 3 limiter tables | `CREATE TABLE` / `CREATE INDEX` in `backend/store/db.py`; `CREATE TABLE` in `backend/helpers/login_limiter.py` |
| 17 tools in global chat, 16 in project chat; 10 SSE events | `TOOL_SCHEMAS` and `PROJECT_TOOL_SCHEMAS` (each extended by `STUDY_TOOL_SCHEMAS`) in `backend/helpers/agent_tool_schemas.py`; `_sse(` call sites vs. `parseSSE`'s dispatch table |
| 7 models | `ALLOWED_MODELS` in `backend/config.py` |
| 7 tool rounds, 5 searches per message | `max_iters` default of `stream_agent` in `backend/helpers/agent.py`; `SEARCH_CALLS_PER_MESSAGE` in `backend/config.py` |
| 1 remaining `TRN` call site | `grep -rn "TRN" --include="*.py" backend/` — most hits are docstrings explaining avoidance |
| SQLite journal mode: DELETE under `/ddn_scratch`, WAL elsewhere | `_JOURNAL_MODE` in `backend/store/db.py` |
| 888 unit tests in 53 files; 62 e2e tests in 10 files (15 of them `e2e_llm`) | From `backend/`: `pytest --collect-only -q -m "not e2e"`, then `-m e2e` and `-m e2e_llm`. Collection needs `OPENAI_API_KEY` set; any value works |
| Every `path :: symbol` citation resolves | Grep each symbol name in the named file |

If you change the SSE segment contract, [`06-streaming-and-chat.md`](06-streaming-and-chat.md) carries a five-item checklist of everything that must change with it.
