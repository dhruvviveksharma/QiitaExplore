# Appendix C — Agent Tools and the SSE Protocol

*The exact tool schemas the model sees, and the exact wire protocol the browser receives — the two halves of a contract that only holds together if `agent_tool_schemas.py`, `agent_tools.py` (and the study-tool modules), `agent.py`, `chat_turn.py`, and the frontend segments model change in lockstep.*

---

## Scope: both chat streams

Agentic tool-calling runs on both streaming endpoints:

| Route | Schemas | Search |
|---|---|---|
| `POST /api/global-chats/<chat_id>/message/stream` (`global_chat_routes.py`) | `TOOL_SCHEMAS` | Public Qiita |
| `POST /api/projects/<pid>/chats/<cid>/message/stream` (`chat_routes.py`) | `PROJECT_TOOL_SCHEMAS` | Local SQLite membership only |

Both routes hand the turn to one shared generator, `helpers/chat_turn.py :: stream_chat_turn`, which runs `stream_agent` and translates its events onto the wire. `helpers/agent_tools.py :: execute_tool` sends the 13 shared study tools to `helpers/study_tools.py :: execute_study_tool` first — in project scope, the ones that take a study check workspace membership themselves — and routes every other name by `scope`. Project scope rejects the global tool names fail-closed ("not available in a workspace chat"). `/pin` and `/report` slash commands remain non-agentic on both routes; the study slash commands run the agent with a forced tool ([below](#forced-tools-study-slash-commands)).

---

## Tool schema conventions

`backend/helpers/agent_tool_schemas.py` defines the schema lists in OpenAI function-calling format:

- **`TOOL_SCHEMAS`** — global chat, 17 tools: `search_studies`, `get_study_report`, `pin_study`, `search_by_sample`, plus the 13 `STUDY_TOOL_SCHEMAS`.
- **`PROJECT_TOOL_SCHEMAS`** — project chat, 16 tools: `search_project_studies`, `get_project_study_report`, `pin_study`, plus the same 13.
- **`STUDY_TOOL_SCHEMAS`** — `get_study_preps`, `show_study_samples`, `get_sample_metadata`, `get_prep_graph`, `list_artifact_files`, `add_to_chat_aggregation`, `save_chat_aggregation`, `list_aggregations`, `propose_aggregation_add`, `add_to_workspace`, `create_workspace`, `export_table`, `resolve_study`. The module's last two lines append them to both lists. `STUDY_TOOL_NAMES`, the set of their names, is what `execute_tool` dispatches on.

Each route passes its list through `stream_chat_turn` as the required `tools=` argument to `stream_agent`. The list is passed directly as `tools=` to `client.chat.completions.create(...)` for every NRP-Nautilus (`provider: "nrp"`) model. For Anthropic models (`provider: "anthropic"` in `config.py :: MODEL_METADATA`), `backend/helpers/agent.py :: _openai_tools_to_anthropic` reshapes each entry into `{"name", "description", "input_schema"}` — `input_schema` is the OpenAI `parameters` object, passed through unchanged. No field is added, dropped, or renamed in translation, so the JSON Schema itself — types, the `required` list, and every prose description the model reads to decide what synonyms to fill in — is identical between providers. The translation runs once per turn, at the top of `_stream_anthropic_agent`, not once per loop iteration.

Provider selection happens in `config.py :: get_client(model)`, which `stream_agent` calls once to get `(llm_client, provider)`. Chat routes never branch on tool capability — every model in the roster supports tool calls (the old `model_supports_tools()` helper is gone).

### The `active_tools` mutation

`search_studies` and `search_project_studies` may run up to `SEARCH_CALLS_PER_MESSAGE` (default 5) times per user message. Both provider loops track a local `search_calls_used` counter, incremented when `_execute_tool_call` returns `consumed_search_slot=True` — which it does only for an *executed* search: an empty-input early return (`ToolResult.executed=False`) or a crashing search does not consume a slot. `_execute_tool_call` returns the triple `(result_text, consumed_search_slot, failed)`; `failed` is the structured fact that the tool raised, which the loops use for the fallback text instead of sniffing `result_text`. Once the counter reaches the cap, `_tools_within_search_budget` strips both budgeted search tools from the schema handed to the model on every subsequent round (both wire shapes — OpenAI `{"function": {"name": …}}` and Anthropic `{"name": …}`), and a further attempted call short-circuits with a "synthesize from the results you have" message without executing.

This is enforced at the schema level, not just by the tool description — past the cap, the model cannot see the search tools as options at all. The other tools remain available on every iteration up to `max_iters` (default `7` in `stream_agent`; the routes pass none, the CLI harness passes `10`). That includes `search_by_sample`, which is not budgeted: it is never stripped and can run in every round (TKT-112). [`05-agent.md`](05-agent.md) covers the design rationale (schema mutation over prompt instruction); this appendix covers only the mechanics.

### Forced tools (study slash commands)

A study slash command (`frontend/js/chat_slash.js`, e.g. `/graph 10317 1115`) sends `force_tool: {name, args, text}` in the POST body. `helpers/request_utils.py :: parse_force_tool` answers **400** unless the name is a study tool this route offers (never `resolve_study`), the args use only that tool's own properties, and no `/report` or `/pin` rides along. `helpers/forced_tool.py :: ForcedPlan` then drives the first round or rounds:

- A tool that needs a study but got no `study_id` gets a `resolve_study` round first. If that resolves, the target tool runs for that study; if it is ambiguous, the plan ends with one round offering no tools, in which the model asks the user to pick.
- Each forced round offers only the forced tool's schema and sets `tool_choice`. Claude models get Anthropic's named choice. NRP models get whatever `MODEL_METADATA[model]["forced_tool_choice"]` says: `"required"`, `"named"`, or nothing when unset. All four carry `"required"` today.
- Text the model writes in a forced round is not streamed: the widget is the answer, and the model comments afterwards.
- If the model still doesn't call the tool, the loop calls it anyway with the forced args, under a synthetic call id `force_<12 hex chars>` (`ForcedPlan.pick`), and logs `force_tool_synthesized`.

### Running label vs. completion label

Every tool call surfaces two distinct human-readable labels, computed by two unrelated functions, at two different points in the call's lifecycle:

| Tool | In-flight label (`agent.py :: _tool_label` / `_study_tool_label`, on `segment_tool_call`) | Completion label (`ToolResult.label`, on `segment_tool_result`) |
|---|---|---|
| `search_studies` | `"Searching: {first 3 terms}…"`, taken from the first non-empty of `organism`, `keywords`, `qualifier`, `body_site`; `"Searching Qiita…"` if all four are empty | `"Searched Qiita database"` / `"Deep-searched Qiita database"`; `"Search studies"` when no terms were given |
| `search_project_studies` | `"Searching workspace: {first 3 keywords}…"`, or `"Listing workspace studies…"` | `"Searched workspace studies"` |
| `get_study_report` | `"Loading report for study {study_id}…"` | `f"Loaded study {id} report"`, or `f"Study {id}"` on failure |
| `get_project_study_report` | `"Loading workspace report for study {study_id}…"` | as `get_study_report` |
| `pin_study` | `"Pinning {n} study/studies…"` | `"Studies pinned"`, or `"Pin studies"` when no ID is valid |
| `search_by_sample` | `"Sample search: {first 2 field=value pairs}, {first 2 keywords}…"`, or `"Searching sample metadata…"` if empty | `"Searched sample metadata"`; `"Sample metadata search"` with no criteria |
| `resolve_study` | `'Finding the study for "{text, first 40 chars}"…'` | `"Study found"`, `"Which study?"`, `"No matching study"` or `"Study not found"` |
| `get_study_preps` | `"Loading preps for study {id}[ · {data_type}]…"` | `f"Preps of study {id}"` |
| `show_study_samples` | `"Loading samples for study {id}[ · prep {p} \| · {data_type}]…"` | `f"Samples of study {id}"` |
| `get_sample_metadata` | `"Loading metadata for sample {sample_id}…"` | `f"Sample {sample_id}"` |
| `get_prep_graph` | `"Loading processing graph for study {id}[ · prep {p}]…"` | `f"Processing graph of study {id}"` |
| `list_artifact_files` | `"Listing files for study {id}[ · artifact {a} \| · prep {p}]…"` | `f"Files of study {id}"` |
| `propose_aggregation_add` | `"Preparing aggregation proposal for study {id}…"` | `"Aggregation proposal"` |
| `add_to_chat_aggregation` | `"Adding study {id} to this chat's aggregation…"` | `"Added to this chat's aggregation"`; `"Chat aggregation"` when nothing was added |
| `save_chat_aggregation` | `"Saving this chat's aggregation…"` | `"Saved aggregation"`; `"Save aggregation"` on a refusal |
| `list_aggregations` | `"Loading your aggregations…"` | `"Your aggregations"`; `"Aggregations"` on a refusal |
| `add_to_workspace`, `create_workspace` | `"Adding {n} study/studies to {workspace}…"`, or `"Creating workspace {name}…"` with no studies | `f"Added to {name}"` or `f"Created workspace {name}"` |
| `export_table` | `"Preparing {CSV\|TSV} file…"` | `f"Prepared {name}.{fmt}"`, or `f"Export of {name}"` for an aggregation |

Two completion labels cut across tools. A study, workspace or export tool that refuses (bad or out-of-workspace `study_id`, a private study, no signed-in user, …) returns `f"{name} failed"` (`study_tools.py :: _err`). A tool that raises gets the same label from the loop. A budgeted search past the cap gets `f"{name} skipped"` without running.

The in-flight label is derived purely from the model's **arguments** — it exists so the user sees *what* is being searched for or loaded while the tool is still running, before any result exists. The completion label is set by the tool when it returns. For the search, report and pin tools it is fixed apart from the empty-input and failure variants, with `search_studies` the only one branching on an execution detail, `deep_search`. The study tools name the study, sample or file they produced. `_safe_tool_label` wraps `_tool_label`: if the model's arguments are malformed enough to make the label code raise (minimax-m2 once sent an object where a list belongs), the label falls back to `f"Running {name}…"` instead of ending the turn. That is also the fallback for an unknown name, but every registered tool has an explicit case.

### Testing tool schemas without a live model

`backend/agent_harness.py --tool <name> --args '<json>'` calls `execute_tool` directly — the same dispatcher `stream_agent` uses — with no LLM in the loop at all. It prints the tool's full `ToolResult.text` (what the model would have read), `label`, `detail`, and elapsed time, via a traced wrapper (`_traced_execute_tool`) that the harness monkey-patches over `agent_mod.execute_tool`. This is the fastest way to check a schema or tool-body change against real data: `bash run_agent_harness.sh --tool search_studies --args '{"organism":["mouse"]}'` exercises the full text-search + sample-probe path and prints the exact string the LLM would receive, without spending an LLM call or needing a tool-capable model configured at all.

### How a tool call is assembled from streaming deltas

Neither provider hands `stream_agent` a complete tool call in one piece — both stream it in fragments that have to be accumulated before `execute_tool` can run.

**OpenAI-compatible path** (`stream_agent`'s main loop): each chunk's `delta.tool_calls` is a list of partial updates keyed by `tc.index`, not by call ID — `tool_call_map[idx]` starts as `{"id": "", "name": "", "arguments": ""}` and is mutated in place as chunks arrive: `tc.id` (once, when present), `fn.name` and `fn.arguments` are **concatenated** onto the running strings on every chunk that carries them, since providers may split a function name or a JSON arguments string across multiple deltas. Only after the stream ends (`finish_reason == "tool_calls"`, or any finish reason in a forced round) does the loop parse each accumulated string with `agent.py :: _json_args` — `json.loads(tc["arguments"] or "{}")` — in index order.

**Anthropic path** (`_stream_anthropic_agent`): a `content_block_start` event with `cb.type == "tool_use"` opens `current_block = {"id": cb.id, "name": cb.name}` and resets `current_json = ""`; subsequent `content_block_delta` events of type `input_json_delta` append `d.partial_json` to `current_json`; `content_block_stop` parses the fully-accumulated string and appends `{"id", "name", "args"}` to `tool_uses`. Unlike the OpenAI path, the tool's `name` arrives whole in one event rather than being built incrementally.

**Both paths swallow a malformed-JSON arguments string the same way** — `json.loads(...)` wrapped in `try/except json.JSONDecodeError`, defaulting to `{}` rather than raising. A tool call with unparseable arguments still executes with empty args; for tools with required parameters (`get_study_report`, `pin_study`, the study tools), the tool's own coercion (e.g. `int(args.get("study_id") or 0)` → `0`) or emptiness check then produces that tool's normal failure `ToolResult` rather than crashing the turn.

**A fixed, provider-asymmetric token cap.** Every Anthropic call in this module — both the main loop's `messages.stream(...)` and the forced-synthesis fallback — passes `max_tokens=4096` explicitly; the Anthropic SDK requires it. The OpenAI-compatible `client.chat.completions.create(...)` calls pass no `max_tokens` at all, deferring entirely to the endpoint's own default. A very long synthesized answer can therefore be cut off mid-sentence on an Anthropic model in a way it structurally cannot be on an NRP-Nautilus model, purely because of this asymmetry — nothing in the SSE wire format signals that a `token` stream ended because of a length cap versus a natural stop.

---

## Per-tool reference

| Tool | Chats | Required params | Counts toward the search budget? | Writes? |
|---|---|---|---|---|
| `search_studies` | global | none | **yes** — up to 5 executed calls per message, then removed from the schema | no |
| `search_project_studies` | project | none | **yes** — the same budget | no |
| `get_study_report` | global | `study_id` | no | no — it does not pin |
| `get_project_study_report` | project | `study_id` | no | no — rejects studies outside the workspace |
| `pin_study` | both | `study_ids` | no | **yes** — pins to this chat (cap 10) |
| `search_by_sample` | global | none (but needs ≥1 of `field_filters`/`keywords`) | **no** — unbudgeted (TKT-112) | no |
| `get_study_preps` | both | `study_id` | no | no |
| `show_study_samples` | both | `study_id` | no | no |
| `get_sample_metadata` | both | `study_id`, `sample_id` | no | no |
| `get_prep_graph` | both | `study_id` | no | no |
| `list_artifact_files` | both | `study_id` | no | no |
| `add_to_chat_aggregation` | both | `study_id` | no | **yes** — this chat's aggregation |
| `save_chat_aggregation` | both | `name` | no | **yes** — saves this chat's aggregation under a name |
| `list_aggregations` | both | none | no | no |
| `propose_aggregation_add` | both | `study_id` | no | no — it never writes |
| `resolve_study` | both | `text` | no | no |
| `add_to_workspace` | both | `study_ids` | no | **yes** — a workspace (creates it for a new name) |
| `create_workspace` | both | `name` | no | **yes**; reuses an existing exact name |
| `export_table` | both | `source` | no | stores a `chat_exports` row (except `aggregation`) |

The last thirteen are the study, aggregation, workspace and export tools (`helpers/study_tools.py`, `aggregation_tools.py`, `workspace_tools.py`, `export_tools.py`), in both chats. Their arguments, rules and payloads are in [`05-agent.md`](05-agent.md#study-detail-tools-added-2026-10).

### search_studies

Full-text and sample-metadata search over public Qiita studies. No parameter is required — the tool schema's `required` list is empty.

| Name | Type | Required | Description (summarized — full text in `agent_tool_schemas.py :: TOOL_SCHEMAS`) |
|---|---|---|---|
| `organism` | `array<string>` | no | Host/focal organism — common names, Latin binomials, strains, plural forms. |
| `qualifier` | `array<string>` | no | Condition/context modifiers: wild vs. captive, treated vs. control, life stage, diet. |
| `body_site` | `array<string>` | no | Anatomical location or environmental niche, with ontology synonyms. |
| `condition_or_intervention` | `array<string>` | no | Disease, treatment, or experimental manipulation, including abbreviations. |
| `entities` | `array<{text: string, type: "pi"\|"project"\|"cohort"\|"institution"\|"unknown"}>` | no | Named people or groups — only when the user names one. Only `type: "pi"` triggers a hard PI filter, after resolving the name in `qiita.study_person`; the other types are scored as keywords only. |
| `project_or_pi` | `array<string>` | no | **Deprecated — prefer `entities`.** Still pooled as keywords, and folded into the entity list as type `unknown`, so it never triggers the PI filter. |
| `keywords` | `array<string>` | no | Catch-all for terms outside the typed slots, or flat keyword queries. |
| `data_types` | `array<string>` | no | AND filter over 10 valid values (`16S`, `Metagenomic`, …) — only when the user explicitly names a sequencing type. |
| `investigation_types` | `array<string>` | no | Narrower sub-filter (~18 studies matched); discouraged by its own description. |
| `tags` | `array<string>` | no | AND filter on curation tags (`qiita.per_study_tags`) — only when the user asks for a tag. The only confirmed value is `GOLD`. |
| `limit` | `integer` | no | Clamped to 1–10 server-side; schema default 10. The chat/LLM list is capped at 10 — the full ranked match set rides `ui_payload.all_result_studies` to the results panel. |

**Example call args**, as the model might fill them for "wild mice gut microbiome":

```json
{ "organism": ["mouse", "mice", "wild mouse", "Mus musculus"],
  "qualifier": ["wild", "wild-caught", "feral"],
  "body_site": ["gut", "fecal", "stool"], "limit": 8 }
```

**What the model sees back:** `_tool_search_studies` runs a text search (`search_studies_with_sql`) and a sample-metadata probe (`search_studies_by_sample_meta`) on every call — see [`04-search.md`](04-search.md) for how those are bounded and merged — then renders the merged, re-ranked, limit-trimmed list through `_format_discovery_study_list` (24,000-char budget) as `ToolResult.text`. When more studies matched than are shown, the header says so and tells the model the full ranked list is already in the user's results panel. An empty result set returns the literal string `"No matching public studies found for those keywords."` instead of an empty list.

The merge step itself is worth naming explicitly, since it determines what `via` ends up being in `ui_payload`. Two lists are concatenated, text first:

- text-search hits (`text_studies`, over-fetched at `max(40, limit * 2)` rows — always 40, since `limit` is at most 10);
- sample-metadata hits (`sample_studies`, already excluding any `study_id` the text search found).

They are deduplicated by `study_id` on first occurrence, so a study appearing in both lists is tagged `via: "text"`. The merged list is then re-ranked by `services/relevance.py :: finalize_search_results`, which discards the SQL score and recomputes it:

- per expanded keyword: title 30, PI name 20, alias 15, abstract 10 (`RELEVANCE_WEIGHTS`);
- plus 1 for each keyword found in the study's sample metadata;
- ties broken by sample count;
- then, when a `pi` entity resolved, the PI veto drops studies whose PI doesn't match.

`RELEVANCE_WEIGHTS` also holds `exact_id` (1000) and `title_phrase` (25), but this tool passes neither boost. The top `limit` go to the model; the full ranked list rides `ui_payload.all_result_studies`. The sample-metadata leg receives the full expanded keyword list, not an organism-only subset; [term pooling](#term-pooling-reference) covers which terms each probe actually uses.

**label / detail:** `"Deep-searched Qiita database"` or `"Searched Qiita database"` depending on `deep_search`. `detail` reports the trimmed result count plus a sample-metadata sub-count, e.g. `"top 8 results (incl. 3 from sample metadata of ≤500 studies)"` or `"top 8 results (sample scan: 0 matches, ≤500 studies)"`. When a `pi` entity was given, it ends with a PI clause: `" · PI: {names} ✓"`, or `" · PI '{name}' not found — unfiltered"`.

**ui_payload (success):**

```json
{ "kind": "tool_call", "tool": "search_studies",
  "args": {"keywords": [...], "data_types": [...]|null, "limit": 8},
  "sql_query": "...", "applied_filters": {},
  "result_summary": "top 8 of 23 studies",
  "result_studies": [{"study_id": 10317, "study_title": "...", "pi_name": "...",
                       "num_samples": 412, "data_types": "Metagenomic", "via": "text"}],
  "all_result_studies": [ "...same row shape, every match..." ],
  "total_matches": 23 }
```

`args.keywords` is the pooled `raw_kws` (below), not the model's slots. `sql_query` is the literal SQL text search executed (`search_studies_with_sql(..., return_sql=True)`), not a display approximation. `applied_filters` is `{"pi": {"input", "resolved", "veto_applied"}}` when a `pi` entity was given, else `{}`. `via` is `"text"` or `"sample_metadata"` per study, reflecting which search found it — text hits win on overlap.

**Failure mode — shape divergence.** If no keywords are pooled at all (`raw_kws` empty across every slot and entity), `_tool_search_studies` returns early with a **smaller** `ui_payload`: `{"kind": "tool_call", "tool": "search_studies", "args": {"keywords": []}, "result_summary": "no keywords"}`, with label `"Search studies"` and detail `"no keywords"`. It lacks `sql_query`, `applied_filters`, `result_studies`, `all_result_studies` and `total_matches`, and as `executed=False` it does not use a search-budget slot. Any frontend renderer for this tool's `ui_payload` must treat those keys as optional.

**Side effects:** none — no pin, no write. Bounding rules (candidate caps, thread pool ≤ 16, per-statement timeout) live in `helpers/sample_search.py`; see [`04-search.md`](04-search.md).

**`deep_search` is out of the model's hands.** It is not a property in this tool's JSON schema at all — the model cannot set or request it; the global prompt only tells it that "the deep scan probes the ~500 largest public studies". It originates as a plain boolean in the global route's POST body: `routes/global_chat_routes.py` reads `bool(data.get("deep_search"))`, so an omitted flag is `False`. The web frontend's global chat always sends `deep_search: true`. The project route never reads it (`stream_chat_turn` defaults it to `False`), and project chat has no `search_studies` anyway. It threads through `stream_chat_turn` and `stream_agent(..., deep_search=deep_search)` as a Python keyword argument, and reaches `_tool_search_studies` via `execute_tool(..., deep_search=deep_search)`. Its only effects are widening the sample-search candidate cap (`SAMPLE_SEARCH_DEEP_CANDIDATES=500` vs. `SAMPLE_SEARCH_DEFAULT_CANDIDATES=40`) and switching the completion label to `"Deep-searched Qiita database"`. Every other tool ignores it — `execute_tool`'s signature accepts `deep_search` for all tools uniformly, but only `_tool_search_studies` reads it.

---

### get_study_report

Loads full sample-level metadata for one study. It does **not** pin: the global prompt says so ("This does NOT pin the study"), and pinning is `pin_study`'s job alone.

| Name | Type | Required | Description |
|---|---|---|---|
| `study_id` | `integer` | **yes** | The Qiita study ID to fetch. |

**What the model sees back:** `_build_full_samples_block(study_id, budget_chars=PINNED_CHARS_PER_STUDY)` — a compact per-sample metadata block, clipped to 60,000 characters by default, from up to 500 fetched samples (`max(REPORT_SAMPLE_LIMIT, budget_chars // 120)`) — prefixed with a one-line sample count summary.

**ui_payload:** unlike the search and pin tools, this is **not** wrapped in a `{"kind": "tool_call", ...}` envelope. It is the raw return of `_build_samples_report_payload(study_id)` — `{"kind": "samples_report", "study_id": int, "header": {study_id, study_title, study_abstract, pi_name, pi_affiliation, num_samples, data_types, num_preps}, "samples": [...]}`. This is the same payload shape emitted by the `/report` slash-command path (`helpers/request_utils.py :: stream_samples_report`) via the `ui` SSE event — `get_study_report` reuses it verbatim so one frontend renderer (`SamplesReportBubble`) serves both entry points.

**Failure mode:** `_build_samples_report_payload` raises `ValueError` when the study is private or has zero samples/preps. Caught in `_tool_get_study_report`, which returns `text="Study {id} is private or has no accessible data in Qiita."`, `label=f"Study {id}"`, `detail="private or not found"`, and `ui_payload` left at the dataclass default of `None`.

---

### search_project_studies and get_project_study_report

The project chat's search and report tools (`agent_tools.py :: _tool_search_project_studies`, `_tool_get_project_study_report`) see only the studies saved in the workspace, read from SQLite. In a chat with no workspace, both answer `"This chat is not attached to a workspace."`

- **`search_project_studies(keywords?, limit?)`** — `limit` clamped 1–20, default 10. Each saved study scores one point per keyword found, case-insensitively, in its title, abstract, PI, data types or summary. Studies scoring zero drop out, and ties sort by study ID. Empty `keywords` lists every workspace study. Label `"Searched workspace studies"`. The `ui_payload` is `{"kind": "tool_call", "tool": "search_project_studies", "args": {"keywords", "limit"}, "result_summary", "result_studies"}`, every row with `via: "project"`, and it has this full shape even with no matches. It shares the search budget with `search_studies`.
- **`get_project_study_report(study_id)`** — the same text block and `samples_report` payload as `get_study_report`, after a membership check. A study outside the workspace returns `"Study {id} is not part of this workspace."`, label `f"Study {id}"`, detail `"not in workspace"`, `ui_payload: null`.

---

### pin_study

Attaches studies to the chat for persistent context on every subsequent turn.

| Name | Type | Required | Description |
|---|---|---|---|
| `study_ids` | `array<integer>` | **yes** | Qiita study IDs to pin. |

Input is truncated to the first 10 entries before validation (`study_ids[:10]`), independent of how many are already pinned — the real cap enforcement happens inside `_pin_studies_validated` (`store/cache.py :: PINNED_STUDIES_PER_CHAT_CAP = 10`; see [Appendix B](appendix-b-sqlite-schema.md#table-chat_pinned_studies)).

**Example call args:** `{"study_ids": [10317, 11223, 11224]}`.

**What the model sees back:** a text summary built from `_pin_studies_validated`'s four-tuple: counts of `pinned_now`, `invalid` (not found/private — and, in a project chat, not in the workspace), and `rejected` (cap reached), plus the full `all_pinned` list.

**ui_payload:**

```json
{ "kind": "tool_call", "tool": "pin_study",
  "args": {"study_ids": [10317, 11223]},
  "result_summary": "2 pinned: 10317, 11223" }
```

**Failure mode:** if every entry in `study_ids` fails `int()` coercion, the tool returns `text="No valid study IDs provided to pin."`, `label="Pin studies"`, `detail="none"`, `ui_payload=None`.

---

### search_by_sample

Searches recorded sample-level metadata directly, rather than study titles/abstracts.

| Name | Type | Required | Description |
|---|---|---|---|
| `field_filters` | `array<{field: string, value: string}>` | no | Each object names one sample-metadata column (`field`) and a `value`; a sample matches when that column's value contains `value`, ignoring case. Each object requires both keys; the array itself is optional. |
| `keywords` | `array<string>` | no | Free-text terms, each matched (case-insensitive substring) anywhere in a sample's metadata. |
| `data_types` | `array<string>` | no | Restrict candidate studies to these data types. |
| `limit` | `integer` | no | Clamped 1–20; schema default 8. |

No top-level parameter is required, but the tool refuses to run unless **at least one** of `field_filters` or `keywords` is non-empty after filtering — see failure mode below.

**Example call args**, for "IBD patients with rectal samples":

```json
{ "field_filters": [{"field": "disease", "value": "IBD"},
                     {"field": "body_site", "value": "rectum"}],
  "limit": 8 }
```

**What the model sees back:** `search_studies_by_field_filters(..., max_candidates=200, pool_size=16)` results, trimmed to `limit` and rendered through the same `_format_discovery_study_list` used by `search_studies`. The candidate count is always 200 — `deep_search` does not apply — and each per-study probe uses at most 10 filters and 10 keywords (`helpers/sample_search.py :: _MAX_KEYWORDS_PER_PROBE`). The tool is outside the search budget, so the model can run this fan-out in every round (TKT-112). `detail` is `"{n} studies"` or `"no matches"`.

**ui_payload:**

```json
{ "kind": "tool_call", "tool": "search_by_sample",
  "args": {"field_filters": [...], "keywords": [...], "data_types": [...]},
  "result_summary": "5 studies",
  "result_studies": [{"study_id": ..., "study_title": ..., "pi_name": ...,
                       "num_samples": ..., "data_types": ..., "via": "sample_metadata"}] }
```

Every entry's `via` is hardcoded to `"sample_metadata"` — unlike `search_studies`, this tool has no text-search leg to distinguish from.

**Failure mode — shape divergence.** With both `field_filters` and `keywords` empty, the early return is `{"kind": "tool_call", "tool": "search_by_sample", "args": {}, "result_summary": "no criteria"}`, with label `"Sample metadata search"` — again missing `result_studies`, mirroring `search_studies`'s no-keywords case.

---

## Term pooling reference

`backend/helpers/agent_tools.py :: _collect_terms(args)` is what turns `search_studies`'s typed slots and named entities into the flat keyword lists the SQL and sample-probe layers consume. It returns a `(raw_kws, detect_kws)` pair.

| Order | Source | Feeds `detect_kws`? |
|---|---|---|
| 1 | `organism` | no |
| 2 | `qualifier` | no |
| 3 | `body_site` | no |
| 4 | `condition_or_intervention` | no |
| 5 | `project_or_pi` (deprecated) | no |
| 6 | `keywords` | **yes — the only source** |
| 7 | entity texts — `entities[].text`, plus `project_or_pi` folded in by `services/relevance.py :: normalize_entities` | no |

`raw_kws` pools them in that exact order, deduplicating on first occurrence (`if t not in seen`) — so a `project_or_pi` string already pooled at step 5 is not added again at step 7. `detect_kws` is built from the `keywords` slot alone.

**Why the order matters — and when it doesn't.** `raw_kws` is passed to `services.study_service.expand_keyword_variants`, which builds its output in three tiers, finishing each before the next:

1. every input term, in pooling order;
2. each term's morphological variant (irregular plurals like `mouse → mice`, otherwise a naive `+s`);
3. members of the term's `DOMAIN_SYNONYM_GROUPS` (`gut → intestine, stool, …`).

It then slices the result to 80 terms (`expanded[:80]`; see [`04-search.md`](04-search.md#path-2--the-canonical-sql-builder)). With 80 or fewer direct terms, the cap sheds only synonyms and variants, never a term the model wrote. Past 80 direct terms the pooling order decides: the cap drops entity texts first, then the catch-all `keywords`, while organism, qualifier, body-site and condition terms survive. The order also decides what the sample-metadata probes see. Each per-study probe uses only the first 10 expanded terms (`helpers/sample_search.py :: _MAX_KEYWORDS_PER_PROBE`), and the tiering fills those with direct terms, in pooling order, before any variant or synonym.

**Why `detect_kws` is scoped to `keywords` only.** `detect_data_types(detect_kws)` (in `study_service.py`) maps synonyms to canonical Qiita data types (e.g. `"shotgun"`, `"WGS"`, `"whole genome shotgun"` → `Metagenomic`) via `study_service.py :: DATA_TYPE_SYNONYMS`, and the result is AND-ed onto the search as a hard filter. A match needs the whole lowercased term, or one of its whitespace-separated words, to equal a synonym exactly — so `"whole genome sequencing"` matches nothing. If `detect_kws` pooled every slot, a biological term like `"metagenomics"` typed into `condition_or_intervention` would silently narrow the search to one data type the user never asked for. Scoping detection to the `keywords` catch-all is the mechanism that prevents that: a user who explicitly names a sequencing type is expected to either use the `data_types` parameter directly, or phrase it as a bare keyword.

`DATA_TYPE_SYNONYMS`'s ten top-level keys are exactly the ten values the `search_studies` schema documents as "valid" for the explicit `data_types` parameter — there is no canonical Qiita data type that `detect_data_types` can surface but `data_types` cannot accept directly, and vice versa. Auto-detection and explicit filtering are drawing from the same closed vocabulary; they differ only in how a caller reaches it (implicitly, via a keyword the model happens to type, versus explicitly, via the typed parameter).

### Worked example

Given these arguments (cross-slot duplicate `"mouse"` intentional, to show dedup):

| Slot | Value |
|---|---|
| `organism` | `["mouse", "mice"]` |
| `qualifier` | `["wild"]` |
| `body_site` | `["gut", "mouse"]` |
| `condition_or_intervention` | `[]` |
| `project_or_pi` | `[]` |
| `keywords` | `["gut microbiome"]` |
| `entities` | `[]` |

`_collect_terms` walks the slots in priority order, adding each string to `seen` on first sight:

```
raw_kws    = ["mouse", "mice", "wild", "gut", "gut microbiome"]
detect_kws = ["gut microbiome"]
```

The second `"mouse"` — pooled from `body_site`, after `organism` already contributed it — is dropped by the dedup check, even though it came from a different slot. `detect_kws` contains only the `keywords` entry, so `detect_data_types(["gut microbiome"])` finds no synonym match and `effective_types` is `None` unless the caller also passed `data_types` explicitly — a query about "gut microbiome" alone never triggers an assay filter.

---

## SSE wire format

`backend/helpers/llm_helpers.py :: _sse` is the single formatter used by every streaming route:

```python
def _sse(event: str, payload: dict):
    return f"event: {event}\ndata: {json.dumps(payload)}\n\n"
```

Each frame is `event: <name>\ndata: <json>\n\n` — a named SSE event with one JSON data line, terminated by a blank line. `backend/helpers/request_utils.py :: sse_response` wraps the generator in a Flask `Response` with `mimetype='text/event-stream'` and headers `Cache-Control: no-cache`, `X-Accel-Buffering: no` (the latter defeats nginx/proxy response buffering, which would otherwise hold the whole stream until it closes).

Bare `: keepalive\n\n` comment lines — no `event:`, no `data:` — are interleaved at points where a slow step (context building, pinned-report fetch) could otherwise leave the connection idle long enough for an intermediary to time it out. A line starting with `:` is an SSE comment by spec; `frontend/js/utils.js :: parseSSE` never matches it against any `event:` prefix, so it parses to a pure no-op — buffer churn with no dispatched handler.

They appear at a fixed set of call sites, all before a step that can take multiple seconds:

- `helpers/chat_turn.py :: stream_chat_turn`, immediately as the turn starts, on both routes — before anything else is computed, so the connection has output before the client even finishes its `fetch`.
- `global_chat_routes.py`'s `build_context`, right after the `pinned_reports` `step_done` (when present).
- `chat_routes.py`'s `build_context`, after the `build_context` step's `step_done` and after `deep_context`'s `step_done`.
- `pin_flow.py :: stream_pin_flow`, after `deep_context`'s `step_done`, shared by both routes' pin flow.

Notably, the agentic path itself (`stream_agent`'s tool loop) has **no** keepalive between tool calls — `token`, `segment_tool_call`, and `segment_tool_result` events are frequent enough during an agent turn that an idle-timeout gap is not expected to occur there.

---

## All SSE events

The complete SSE vocabulary, confirmed by grepping every `_sse(...)` call site against `parseSSE`'s dispatch table:

| Event | Emitted by | Purpose |
|---|---|---|
| `agent_start` | Agent turns (both routes) | Switches the frontend message into segments mode. |
| `segment_tool_call` | Agent turns | A tool is being invoked; carries name/label/args. |
| `segment_tool_result` | Agent turns | A tool call finished; carries label/detail/ui_payload. |
| `token` | Agent turns, the `/pin` acknowledgement, the project `/report` refusal | One chunk of streamed assistant text. |
| `step_start` | Context prep, compaction, pin/report flows, retries, synthesis | A named non-tool step began. |
| `step_done` | The same, except `synthesis` and `llm_generate` | A named step finished. |
| `context_usage` | Agent turns | After each LLM call: what the request held, by part (the composer's context bar). |
| `ui` | `/report` member flow | A structured payload to render inline (samples report). |
| `done` | All successful turns | Terminal event. |
| `error` | All failed turns | Terminal event. |

#### event-agent_start

Emitted once at the start of each agent turn on both routes. Payload: `{}` (empty object). Client: `onAgentStart` sets `segments: []`, flipping from steps/content rendering to segment rendering.

#### event-segment_tool_call

Emitted by `_execute_tool_call` in `agent.py` before a tool runs. Payload: `{"name": str, "label": str, "args": dict}`. `name` is the synthetic identifier `f"tool_{name}_{call_id}"` — the tool name plus the **whole** call id — see the uniqueness note under [the persisted `ui_payload` shape](#the-persisted-ui_payload-shape) below. `label` comes from `agent.py :: _safe_tool_label(name, args)`, a per-tool human-readable string. Client: `onSegmentToolCall(chatId)` closes any open trailing text segment (marks it `done: true`) and appends `{type: 'tool', name, label, args, done: false, result: null}` to `m.segments`.

Example synthetic `name` values, given a provider `call_id` of `"call_a1b2c3d4e5"`:

| Tool | `name` in `segment_tool_call` |
|---|---|
| `search_studies` | `tool_search_studies_call_a1b2c3d4e5` |
| `get_study_report` | `tool_get_study_report_call_a1b2c3d4e5` |
| `pin_study` | `tool_pin_study_call_a1b2c3d4e5` |
| `get_prep_graph` | `tool_get_prep_graph_call_a1b2c3d4e5` |

The call id is whatever opaque id the provider assigned that call. The one exception is a forced round where the model didn't call the tool: there the loop synthesizes `force_<12 hex chars>` from a fresh UUID. A prefix of the id would not be safe — Anthropic's ids all begin `toolu_`.

#### event-segment_tool_result

Emitted by `_execute_tool_call` after the tool returns (or raises). Payload: `{"name": str, "label": str, "detail": str, "ui_payload": dict|null}`. `name` matches the `segment_tool_call` that preceded it. On a caught exception, `label` is `f"{name} failed"` and `detail` is `f"{str(exc)[:60]} · {dt:.1f}s"`, with `ui_payload: null` — the tool loop does not crash the whole turn on a single tool exception; it feeds `f"Tool {name} failed: {exc}"` back to the model as the tool result and continues. On success, `detail` is the tool's own `ToolResult.detail` with an appended `· {elapsed:.1f}s`. A budgeted search attempted past `SEARCH_CALLS_PER_MESSAGE` never runs: its result has `label` `f"{name} skipped"`, `detail` `"search limit reached"` (no elapsed time) and `ui_payload: null`, and the model is told to synthesize from what it has. Client: `onSegmentToolResult(chatId)` maps over `m.segments`, completing every tool segment matching `s.type === 'tool' && s.name === name && !s.done` — see the first-match-vs-every-match asymmetry below.

#### event-token

Emitted during agent turns, by the `/pin` flow's LLM acknowledgement (`pin_flow.py :: stream_pin_flow`, streamed through `llm_chat_stream`), and once for a project `/report` refusal (a study outside the workspace). Payload: `{"token": str}`. Both chat call sites use `onTokenAgent(chatId)`, which appends to the last open text segment or opens a new one. `/pin` and `/report` branches that never enter `stream_agent` still append to `m.content` via the same handler's fallback when `segments` is null.

#### event-step_start / event-step_done

Two events, documented together because they usually pair. Payload for `step_start`: `{"name": str, "label": str}`. Payload for `step_done`: `{"name": str, "label": str, "detail": str}` (detail sometimes omitted). Every step name in use:

| `name` | Emitted by | Paired? |
|---|---|---|
| `build_context`, `deep_context` | the project route's `build_context` (`chat_routes.py`); `deep_context` also by the `/pin` flow | yes |
| `pinned_reports` | the global route's `build_context` (`global_chat_routes.py`), when the chat has pins | yes |
| `compaction` | `helpers/chat_history.py :: prepare_history`, when the replayed history is over budget | yes |
| `context_fit` | `helpers/context_fit.py :: recover`, when the provider rejects a request as too long | yes |
| `retry` | `helpers/llm_retry.py :: run_with_retry`, around each backoff | yes |
| `synthesis` | both agent loops, when the round budget runs out on tool calls ("Tool-round limit (N) reached — writing final answer…") | **no** — closed by `done` |
| `load_samples` | the `/report` flow (`request_utils.py :: stream_samples_report`, or `chat_turn.py` for a project refusal) | yes |
| `pin_studies` | the `/pin` flow (`pin_flow.py :: stream_pin_flow`) | yes |
| `llm_generate` | the `/pin` flow, before its acknowledgement streams | **no** — closed by `done` |

`chat_turn.py :: stream_chat_turn` forwards the agent-side steps (`compaction`, `context_fit`, `retry`, `synthesis`) as they are yielded. An unpaired step is cleared when `done` arrives (`_finalizeStreamedMessage` clears `pendingStep`). Client: `onStepStart` sets `m.pendingStep`; `onStepDone` appends to `m.steps` — regardless of mode, and `AgentMessageBubble` renders both above the segments, so agent turns show steps too. Steps are session-only: they are never persisted into `ui_payload`, so they vanish on reload (TKT-079).

#### event-ui

Emitted by the shared `/report` flow (`request_utils.py :: stream_samples_report`, used by both project and global chat) after a successful `_build_samples_report_payload`. Payload is the raw payload dict itself — `{"kind": "samples_report", "study_id": ..., "header": {...}, "samples": [...]}` — not wrapped in an envelope. Client: `onUi` replaces the whole message: `patchLast(chatId, m => ({...m, ui: payload, content: ''}))`. This is the only handler that clears `content` as a side effect, and it does not touch `segments` — a `/report` message and an agentic message can both end up with a populated `m.ui`, but only the agentic one also has non-null `m.segments`.

#### event-done

Terminal event for a successful turn, on every path. Payload always includes `{"chat_id": str, "persisted": true, "title": str}` — `title` is the chat's current stored title, read fresh from the database after `helpers/chat_turn.py :: _done_payload` joins the turn's background title-generation thread (`helpers/chat_title.py`, capped at 5s); it is the provisional first-60-chars title if the LLM hasn't finished (or wasn't needed), the LLM-generated title if it has, or a rename that landed mid-turn.

Pins ride along, in both scopes, as `"pinned_studies": [ids]` and `"pinned_study_meta": [{"study_id", "study_title"}]`, re-read with `list_pinned_study_meta(chat_id, scope)`:

- after the `/pin` flow, always (`pinned_studies` is then the flow's own `all_pinned`);
- after an agent turn that produced any segment, because `pin_study` may have pinned studies mid-turn without any other event reporting the updated list;
- never after `/report`.

Client: `onDone` calls `applyStreamDone(chatId, payload)`, applying `payload.title` unconditionally (the server value can never be behind a rename) and adopting `pinned_study_meta` when present — this is also where segments get frozen into `m.ui`; see below.

#### event-error

Terminal event for a failed turn, on both routes, from the single `except Exception` in `helpers/chat_turn.py :: stream_chat_turn`, which wraps the whole turn — including exceptions raised deep inside `stream_agent`'s tool loop, since nothing there catches beyond the per-tool `try/except` in `_execute_tool_call`. (One error bypasses it: if the chat no longer exists when the user row is written, the turn ends at once with `{"error": "Chat not found"}`.) Payload: `{"error": str}`, built by `helpers/llm_helpers.py :: friendly_llm_error(e, model)`, which rewrites six kinds of exception (the rows below) into a user-facing sentence before falling back to `str(exc)`:

| Match | Resulting message |
|---|---|
| A context-length rejection from either provider (`is_context_overflow`: 400/413 saying "maximum context length", "prompt is too long", "maximum model length", …) | `"This conversation is too long for {model}, even after compacting. Start a new chat (pin the studies you need), or switch to a model with a larger context window."` |
| `anthropic.RateLimitError` | `"{model} rate limit reached. Please wait a moment and try again."` |
| `anthropic.AuthenticationError` / `PermissionDeniedError` | `"{model} rejected the API key. Check your ANTHROPIC_API_KEY and try again."` |
| `anthropic.APIConnectionError`, or an `APIStatusError` ≥ 500 | `"{model} is currently unavailable. Please try again in a moment."` |
| Any other `anthropic.APIStatusError` | The error's own message (`body.error.message`) |
| Substring match on `"upstream connect error"`, `"connection refused"`, `"remote connection failure"`, `"delayed connect error"`, `"connection reset"`, `"service unavailable"`, `"502"`, `"503"`, `"504"` (case-insensitive) | `"{model} is currently unavailable on NRP-Nautilus. Try selecting a different model from the dropdown below the chat box."` |
| Anything else | `str(exc)` or `exc.__class__.__name__`, verbatim |

Client: `onError` sets the global `compErr` state and patches the last message to `isStreaming: false` with a `⚠️`-prefixed fallback `content` if none was streamed. No `done` event follows an `error` event — they are mutually exclusive terminals.

**What a turn saves, and when.** `stream_chat_turn` saves an agent turn, in either scope, in two writes (`store/chat_turn_persist.py`):

1. **Before the LLM runs** — before context building, even — `append_user_message` writes the user row and the chat's provisional title. An error or Stop can no longer lose the user's message.
2. **On `done`**, `append_assistant_message` writes the assistant row with three things:
   - the joined text;
   - `ui_payload` `{"kind": "agent_segments", "segments", "elapsed_s"}`, or `null` if the turn produced no segment;
   - `model_transcript` — the turn's `transcript_append` entries, each tool result capped at `TRANSCRIPT_TOOL_RESULT_CHARS` (`chat_transcript.py :: truncate_for_persist`), which later turns replay to the model.
3. **On an error, or a Stop** (the client disconnects and the generator is closed, raising `GeneratorExit`), the same call saves the partial turn if any text or segment had arrived. It keeps the segments so far, any open text frozen as a done text segment (`_partial_ui_payload`), and the transcript so far. A turn that produced nothing keeps only its user row, and a failed save is logged, never raised.

`/pin` and `/report` turns work differently. Their route-supplied `persist` callback writes the user and assistant rows as one pair, only once the reply is complete, so a Stop or error during those turns saves nothing. On the client, an `error` leaves `m.segments` unfrozen (`applyStreamDone` never runs on this path), and a reload shows whatever the server saved.

---

## `stream_agent` yield types vs. SSE events

`stream_agent` (and `_stream_anthropic_agent`) yield nine typed dict shapes, listed in `stream_agent`'s docstring. `helpers/chat_turn.py :: stream_chat_turn`, the one consumer in the web product, translates seven onto the wire, keeps one for the database, and drops one:

| `stream_agent` yield `"type"` | SSE event emitted | What else `stream_chat_turn` does with it |
|---|---|---|
| `agent_start` | `agent_start` (payload `{}`) | — |
| `token` | `token` | appends it to the turn's text and the open text segment |
| `segment_tool_call` | `segment_tool_call` | opens a tool segment in `segments_list` |
| `segment_tool_result` | `segment_tool_result` | completes that segment |
| `step_start` / `step_done` | same | — |
| `context_usage` | `context_usage` (payload: the usage dict itself) | saves the turn's last one on the chat |
| `transcript_append` | **none** | collects it; saved as the assistant row's `model_transcript` |
| `reasoning` | **none** | nothing — dropped |

**The gap.** `reasoning` is yielded whenever an OpenAI-compatible reasoning model (e.g. `minimax-m2`) returns a non-empty `delta.reasoning_content` chunk — visible in `stream_agent`'s main loop. `stream_chat_turn` has no branch that forwards `"reasoning"` events onto the SSE wire, and `parseSSE` has no `onReasoning` handler to receive one even if it did. The **only** consumer of this yield type in the entire codebase is `backend/agent_harness.py`, the CLI debugging tool, which patches `agent_mod.execute_tool` and prints reasoning tokens dimmed to the terminal. In the web product, a reasoning model's thinking is silently dropped — the user sees only the tool-call segments and the final synthesized answer, with no indication that reasoning happened at all. Note also that `_stream_anthropic_agent` has no equivalent branch — it never yields `"reasoning"` in the first place, since Claude's streaming API does not expose a comparable field through this integration.

---

## The persisted `ui_payload` shape

On `done`, an agent turn's accumulated segments are frozen into one JSON structure and written to the `ui_payload` column of the scope's message table, `global_chat_messages` or `project_chat_messages` (see [Appendix B](appendix-b-sqlite-schema.md#table-global_chat_messages)):

```json
{ "kind": "agent_segments",
  "segments": [
    {"type": "text", "content": "Here's what I found...", "done": true},
    {"type": "tool", "name": "tool_search_studies_call_a1b2c3d4e5", "label": "Searching: mouse…",
     "args": {"organism": ["mouse"], "body_site": ["gut"]}, "done": true,
     "result": {"label": "Searched Qiita database", "detail": "top 8 results · 1.2s",
                "ui_payload": {"kind": "tool_call", "tool": "search_studies", "...": "..."}}}
  ],
  "elapsed_s": 14 }
```

`elapsed_s` is the turn's wall-clock time in whole seconds — the timeline's "Worked for Ns" (`chat_turn.py :: _segments_payload`). A turn stopped or failed part-way saves the same shape with whatever segments it had.

**Text segment:** `{"type": "text", "content": str, "done": bool}`.
**Tool segment:** `{"type": "tool", "name": str, "label": str, "args": obj, "done": bool, "result": null | {"label": str, "detail": str, "ui_payload": obj|null}}`. The inner `result.ui_payload` is whichever tool-specific shape the per-tool section above describes:

| Tool | Inner `result.ui_payload["kind"]` | Present on failure? |
|---|---|---|
| `search_studies` | `"tool_call"` (reduced fields if no keywords) | yes — reduced shape, not `null` |
| `search_project_studies` | `"tool_call"`, rows tagged `via: "project"` | yes — full shape, empty `result_studies` |
| `get_study_report`, `get_project_study_report` | `"samples_report"` (no `"tool_call"` envelope) | no — `null` on private/not-found/not in workspace |
| `pin_study` | `"tool_call"` | no — `null` on no valid IDs |
| `search_by_sample` | `"tool_call"` (reduced fields if no criteria) | yes — reduced shape, not `null` |
| `get_study_preps` | `"study_preps"` `{study_id, study_title, data_type}` | no — `null` on a refusal or unknown data type |
| `show_study_samples` | `"study_samples"` `{study_id, study_title, prep_id, data_type, total}` | no |
| `get_sample_metadata` | `"sample_metadata"` `{study_id, sample_id}` | no |
| `get_prep_graph` | `"prep_graph"` `{study_id, study_title, prep_id, data_type}` | no |
| `list_artifact_files` | `"artifact_files"` `{study_id, study_title, prep_id, artifact_ids}` | no |
| `propose_aggregation_add` | `"aggregation_proposal"` `{study_id, study_title, scope, file_filter, counts, suggest, blocked, warnings}` | no — `null` on unknown data type / prep |
| `add_to_chat_aggregation` | `"chat_aggregation_update"` `{aggregation_id, study_id, study_title, added_rows, scope, totals, undo, notes, updated_at}` | no — `null` on every refusal (nothing changed) |
| `save_chat_aggregation` | `"aggregation_saved"` `{aggregation_id, name, updated_at}` | no |
| `list_aggregations` | `"aggregation_list"` `{aggregation_ids, chat_aggregation_id, name}` | no — `null` for an unknown name |
| `resolve_study` | `"study_resolved"` `{study_id, study_title}` or `"study_choice"` `{for_tool, text, candidates}` | no — `null` when nothing matched |
| `add_to_workspace`, `create_workspace` | `"workspace_update"` `{project_id, name, created, added: [{study_id, study_title}], skipped: [{study_id, reason}], study_count, updated_at}` | no — `null` on every refusal (no user, bad ids, ambiguous name) |
| `export_table` | `"table_export"` `{source, export_id, name, format, study_id, n_rows, n_columns, columns, preview}`; for `aggregation`: `{source, aggregation_id, name, format, n_studies}` | no — `null` on a refusal or when nothing matches |

Every study-tool payload also carries `result_summary`. The frontend (`chat_study_widgets.js :: STUDY_WIDGET_KINDS`) renders all of these except `study_resolved`, which falls back to its summary line. Whatever the tool, a call that raised, or a search skipped at the budget cap, has `ui_payload: null`.

A frontend renderer switching on `result.ui_payload.kind` must therefore handle `"tool_call"`, `"samples_report"`, and `null`/absent as three genuinely distinct cases per tool, not just success vs. failure.

> **This shape is built twice, independently, and must be kept in agreement by hand.** Server-side, `helpers/chat_turn.py :: stream_chat_turn` assembles `segments_list` as SSE events stream through, for both scopes, and writes it via `append_assistant_message(scope, chat_id, …, ui_payload, model_transcript=…)`. Client-side, `app_state.js :: _finalizeStreamedMessage` (run by `applyStreamDone`, and on Stop) builds the identical structure from the live `m.segments` React state and freezes it into `m.ui` for the current render — this is what the user sees immediately, before any reload. As of this writing the two agree field-for-field, including `args`. The one exception is `elapsed_s`, which each side measures itself — the server from the turn's start, the client from the message's `startedAt` — so the live and reloaded values can differ slightly. If you touch either assembly site, touch both, and re-verify by hydrating a reloaded page — see [`06-streaming-and-chat.md`](06-streaming-and-chat.md) for the full round-trip.

**The first-match-vs-every-match asymmetry.** On `segment_tool_result`, the two assemblies use different matching strategies over an otherwise-identical loop:

- **Server** (`chat_turn.py :: stream_chat_turn`): a plain `for seg in segments_list: if ... : ...; break` — completes the **first** not-done tool segment whose `name` matches, then stops.
- **Client** (`app_state.js :: onSegmentToolResult`): `(m.segments || []).map(s => ... ? {...} : s)` — completes **every** not-done tool segment whose `name` matches.

These produce identical output today **only because** the synthetic `name` (`f"tool_{name}_{call_id}"`) is suffixed with the whole tool-call ID (the provider's, or a fresh `force_…` id for a synthesized forced call), and is therefore unique per invocation — there is never more than one not-done segment with a given `name` for either loop to find. If tool naming ever changes to something non-unique (e.g. dropping the call-id suffix, or reusing names across a synthesized multi-call batch), the two implementations diverge silently: the server would keep completing only the oldest open call of that name, while the client would complete all open calls of that name at once, and a page reload would render differently than the live stream did. Treat call-id-suffixed uniqueness as a load-bearing invariant of this whole subsystem, not an implementation detail.

---

## Event ordering guarantees

- `agent_start` always precedes any `segment_tool_call` or `segment_tool_result` in a given turn — it is the first event `stream_agent` yields, unconditionally, before entering the tool loop.
- Every `segment_tool_call` is eventually paired with a `segment_tool_result` carrying the same `name`, **or** the turn terminates via `done`/`error` first (a client or server crash mid-tool-call, or the generator raising past `_execute_tool_call`'s own `try/except`, leaves an orphaned `done: false` tool segment in the frontend's in-memory state — `applyStreamDone` does not force-close it; `_finalizeStreamedMessage` marks only **text** segments done).
- `token` events may interleave freely with `segment_tool_call`/`segment_tool_result` pairs — the model can emit narrative text before, between, and after tool calls in the same turn, and each such run becomes its own `{type: 'text', ...}` segment, split wherever a tool call interrupts it.
- **Multiple tool calls within one LLM round never interleave with each other.** If a single completion requests several tools at once (e.g. `pin_study` alongside `get_study_report`), `_execute_tool_call` is invoked once per call, in a strict `for` loop — order-preserved via `sorted(tool_call_map)` by chunk index on the OpenAI path, or plain list order (the order `content_block_stop` events arrived) on the Anthropic path. Call *N*'s `segment_tool_result` is always emitted before call *N+1*'s `segment_tool_call` — there is no concurrent tool execution and no possibility of two open (`done: false`) tool segments coexisting from the same round, which is part of why the call-id-suffixed uniqueness discussed above is sufficient rather than merely convenient.
- `step_start`/`step_done` pairs from context prep, compaction, context-fit, pin/report flows, and `llm_retry` nest correctly — none of those emitters issues a second `step_start` before closing the first. There are two deliberate exceptions, each a progress notice closed by `done`. The agent loop's `synthesis` `step_start` announces the forced-synthesis call. The `/pin` flow's `llm_generate` `step_start` announces its acknowledgement. Neither has a `step_done`.
- `done` is always the last event of a successful turn; `error` is always the last event of a failed one. The two are mutually exclusive per turn, and no event of any kind follows either.
- **Forced synthesis can emit `token` events after the last `segment_tool_result` with no intervening tool call.** Both `stream_agent` and `_stream_anthropic_agent` track whether the LLM's final round produced any text (`final_had_synthesis`). If the loop exits — either because `max_iters` was exhausted while the model was still requesting tools, or because the model's very last round was pure tool-calling with no accompanying text — and the last message on the running transcript is a tool result, the code issues one extra, non-streaming-tools completion call solely to obtain closing prose, and re-emits its `token` events on the wire. This means a turn's `token` events are not guaranteed to be contiguous with the round that triggered them; a client cannot assume "no more text is coming" just because the most recent event was `segment_tool_result`. Hitting `max_iters` is reported on the wire as a `step_start` named `synthesis` (plus a `max_rounds_exhausted` line in `agent_turns.log`), and if the forced synthesis then streams nothing, the loop emits a guaranteed fallback `token` explaining why there is no final answer — a turn never ends with zero visible text (`helpers/agent.py :: _emit_silent_end`).

---

## Constants referenced in this appendix

All are read from `backend/config.py` and documented fully in [`appendix-d-configuration.md`](appendix-d-configuration.md); listed here as a quick lookup for the numbers this appendix cites inline.

| Constant | Default | Governs |
|---|---|---|
| `SAMPLE_SEARCH_DEFAULT_CANDIDATES` | `40` | `search_studies` sample-probe candidate cap, `deep_search=False` (e.g. the CLI harness without `--deep`) |
| `SAMPLE_SEARCH_DEEP_CANDIDATES` | `500` | The same cap with `deep_search=True` — every web global-chat turn |
| `SEARCH_CALLS_PER_MESSAGE` | `5` | Executed `search_studies` / `search_project_studies` calls per user message |
| `PINNED_STUDIES_PER_CHAT_CAP` (`store/cache.py`) | `10` | `pin_study` |
| `PINNED_CHARS_PER_STUDY` | `60000` | The report tools' text block |
| `TRANSCRIPT_TOOL_RESULT_CHARS` | `2000` | Per-tool-result cap in a saved turn's `model_transcript` |
| `max_iters` (`stream_agent` parameter) | `7` (default; the routes pass none) / `10` (CLI harness) | Tool-loop round ceiling before forced synthesis |
| `max_tokens` (Anthropic calls only) | `4096` | Hard cap on one completion's output, both main-loop and forced-synthesis calls |
| Tool count | `17` global (`TOOL_SCHEMAS`) / `16` project (`PROJECT_TOOL_SCHEMAS`) | Adding a tool means touching its schema, the dispatcher, `_tool_label`, and — for a widget — the frontend renderer |

---

*See also: [`05-agent.md`](05-agent.md) for how the model is prompted to fill tool arguments and choose between dimensions, and the design rationale behind the search budget and forced synthesis · [`06-streaming-and-chat.md`](06-streaming-and-chat.md) for the full SSE-to-hydration round trip, the dual-authoring hazard, and the segment tri-state · [`04-search.md`](04-search.md) for how `search_studies` and `search_by_sample` bound their underlying queries · [`appendix-d-configuration.md`](appendix-d-configuration.md) for `MODEL_METADATA`, `forced_tool_choice`, and the sample-search candidate caps.*