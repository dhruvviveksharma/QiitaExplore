# 06 — Streaming and the Segment Contract

*The wire protocol between the agent loop and the browser — and the one data structure in this codebase that is built twice, by two languages, and must agree exactly.*

Prerequisites: [`05-agent.md`](05-agent.md) — the segments described here are produced by the tool loop.

---

## Two endpoints stream. Nothing else does.

```
POST /api/projects/<pid>/chats/<cid>/message/stream    ← agentic (project-scoped tools)
POST /api/global-chats/<cid>/message/stream            ← agentic (global tools)
```

Every other endpoint in the application is a plain request/response. All SSE frames anywhere are produced by a single function, `backend/helpers/llm_helpers.py :: _sse`:

```python
def _sse(event, payload):
    return f"event: {event}\ndata: {json.dumps(payload)}\n\n"
```

One formatter for the whole app. If the wire format ever needs to change, there is exactly one place to change it.

Both endpoints are wrapped by `sse_response()`, which sets `text/event-stream`, `Cache-Control: no-cache`, and `X-Accel-Buffering: no`. That last header is what nginx forwards (see [`01-architecture.md`](01-architecture.md)) to keep the proxy from buffering the stream.

Bare `: keepalive\n\n` comment frames are emitted between phases. They carry no data; their purpose is to push bytes through any intermediary that is waiting for output before flushing.

### Why not `EventSource`

The browser's built-in SSE client, `EventSource`, **cannot issue a POST**. It is GET-only, so it cannot carry a message body, and its credential handling is more limited than `fetch`. Chat messages need a body — the message text, the model, pinned study IDs, the deep-search flag.

So `frontend/js/utils.js :: parseSSE` is hand-rolled over `response.body.getReader()`: decode each chunk, append to a buffer, split on `\n\n`, and for each complete frame scan lines for `event:` and `data:` prefixes, `JSON.parse` the data inside a try/catch that yields `{}` on failure, then dispatch through a flat handler table. It also honours an `AbortSignal`, which `EventSource` does not expose cleanly.

The buffer-and-split-on-blank-line detail matters: a frame can arrive across two network chunks, and splitting eagerly would corrupt it.

---

## The ten events


| Event                 | Emitted by | Purpose                                                  |
| --------------------- | ---------- | -------------------------------------------------------- |
| `agent_start`         | agentic    | Switches the message into segment mode                   |
| `segment_tool_call`   | agentic    | A tool invocation began                                  |
| `segment_tool_result` | agentic    | That invocation returned                                 |
| `token`               | both       | One chunk of assistant text                              |
| `step_start`          | pin/report/context prep, history compaction (`compaction`), agent loop (`synthesis`, `context_fit`), `llm_retry` (`retry`) | A named phase began (`build_context`, `load_samples`, `synthesis`, …) |
| `step_done`           | pin/report/context prep, `compaction`, `context_fit`, `llm_retry` | That phase finished (`synthesis` and the pin flow's `llm_generate` have no `step_done`; `done` closes them) |
| `context_usage`       | agentic    | What the last LLM request held, by part — the composer's context bar |
| `ui`                  | both       | A structured render payload replaces the text body       |
| `done`                | both       | Turn complete; carries title and pinned studies          |
| `error`               | both       | Turn failed; carries a user-facing message               |


Exactly ten event types are wired end-to-end: every event `_sse` emits has a handler in `parseSSE`, and every handler corresponds to an emitted event.

With one exception, in the other direction. `stream_agent` yields a `reasoning` type for reasoning-capable models. No route translates it, and `parseSSE` has no handler for it. Reasoning tokens are generated and dropped; only `backend/agent_harness.py` sees them. See [`05-agent.md`](05-agent.md).

### The two endpoints

Both streams use the same agent segment contract. The difference is scope and which preparatory steps run before `stream_agent`:


|                             | Project chat           | Global chat                 |
| --------------------------- | ---------------------- | --------------------------- |
| Agentic path                | always (`PROJECT_TOOL_SCHEMAS`) | always (`TOOL_SCHEMAS`) |
| `agent_start` / `segment_*` | yes                    | yes                         |
| `step_start` / `step_done`  | context prep, pin, report, agent synthesis, retry | pinned_reports, pin, report, agent synthesis, retry |
| Tool search surface         | project SQLite only    | public Qiita DB             |
| Frontend handlers wired     | `onTokenAgent`, segment handlers | same                        |

The frontend mirrors this: both `sendMessage` call sites wire `onTokenAgent`, `onAgentStart`, `onSegmentToolCall`, and `onSegmentToolResult`. `/pin` and `/report` turns on either scope still use the steps/content bubble (`m.steps`, `m.content`) because those branches never enter `stream_agent`.

### Study slash commands (`force_tool`, added 2026-10)

`/preps`, `/graph`, `/files`, `/aggregate` and `/aggregations` are parsed in the browser (`chat_slash.js :: parseStudySlash`) into a `force_tool {name, args[, text]}` body field. Both endpoints accept it. The message itself is sent and saved exactly as typed.

**What the forced round looks like on the wire.** A forced round's tokens are withheld, so it shows up only as `segment_tool_call` and `segment_tool_result`. A synthesized call looks the same as a real one, apart from its `force_…` id. The new `ui_payload` kinds are listed in [Appendix C](appendix-c-agent-tools-and-sse.md).

**Rejected with a 400 before the stream opens** when any of these holds:
- `force_tool` is not an object;
- its JSON is over 2,048 bytes (`helpers/request_utils.py :: _FORCE_TOOL_MAX_BYTES`);
- its name isn't one of the chat's study tools (`resolve_study` is excluded; the server runs it itself);
- its args use keys outside that tool's own schema;
- `text` is over 500 characters;
- it is combined with `/report` or `/pin`.

---



## The segment model

An assistant message is not a string. It is an ordered list of **segments**, each either a run of text or a tool call with its result:

```js
// text segment
{ type: 'text', content: '...', done: false }

// tool segment
{ type: 'tool', name: 'tool_search_studies_call_a3f91c', label: 'Searching…',
  args: {...}, done: false,
  result: null }   // → { label, detail, ui_payload } when it completes
```

This is what produces the interleaved rendering: prose, then a tool card, then more prose. A flat string could not express it.

`AgentMessageBubble` (`agent_timeline.js`) splits the array at the last tool segment. Everything up to and including it goes on a timeline: a "Working · Ns" header, then one node per step and tool call, joined by a rail. The text after it is the answer. When the turn finishes, the timeline folds behind "Worked for Ns" unless one of its widgets is waiting on the user (`study_choice`, `aggregation_proposal`).

`name` is not the tool's name. It is a synthetic identifier, `f"tool_{name}_{call_id}"` (`helpers/agent.py :: _execute_tool_call`) — the tool name plus the provider's full call id (a forced slash-command call uses a synthesized `force_…` id). **The call-id suffix makes it unique per invocation**, and a later section explains why that uniqueness is load-bearing.

### The tri-state

`message.segments` has three meaningful states, and the renderer branches on all three:

```mermaid
stateDiagram-v2
    [*] --> Null: message created<br/>(segments: null)

    Null --> Empty: agent_start received
    Empty: segments = []
    Empty --> Populated: token / segment_tool_call
    Populated --> Frozen: done → applyStreamDone

    Null --> LegacyRender: token appends to m.content
    LegacyRender: renders m.content as markdown

    Frozen: segments frozen AND copied into m.ui
    Frozen --> AgentRender
    Populated --> AgentRender
    AgentRender: renders AgentMessageBubble

    [*] --> Hydrated: page reload
    Hydrated: segments = null<br/>m.ui = persisted ui_payload
    Hydrated --> AgentRender: falls back to m.ui.segments
```




| State                                            | Meaning               | Renderer                                  |
| ------------------------------------------------ | --------------------- | ----------------------------------------- |
| `null`                                           | Not an agent message  | Legacy: markdown of `m.content`           |
| `[]` or populated                                | Live agent message    | `AgentMessageBubble` over the array       |
| `null` **with** `m.ui.kind === 'agent_segments'` | Hydrated from history | `AgentMessageBubble` over `m.ui.segments` |


The renderer's condition accepts either signal, and its data expression falls back across both:

```js
m.segments !== null || m.ui?.kind === 'agent_segments'      // which branch
segments={m.segments ?? m.ui?.segments ?? []}               // which data
```

That fallback is the entire reason a reloaded conversation looks like a live one. The exception is step nodes (context prep, compaction, retry, synthesis): the live timeline draws them from `m.steps`, but they are never added to the segment array, so they vanish on reload (TKT-079).

### How segments are built

Four handlers, applied to the last message in the chat:


| Event                 | Effect                                                                                                                         |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `agent_start`         | `segments = []`. **This is the switch** from legacy mode to agent mode.                                                        |
| `token`               | If `segments === null`, append to `m.content` (legacy). Otherwise append to the trailing open text segment, or push a new one. |
| `segment_tool_call`   | Mark a trailing open text segment `done`, then push a tool segment.                                                            |
| `segment_tool_result` | Find the matching not-done tool segment by `name`; set `done` and attach `result`.                                             |


Every one of these goes through `patchLast`, a functional updater that copies the array but leaves every earlier message referentially identical — so React re-renders one bubble, not the transcript.

---



## The dual-authoring hazard

**This is the most important thing in this document set.** Read it before changing anything in the streaming path.

The segment array is constructed **twice, independently, in two languages**:

```mermaid
flowchart TB
    SA["stream_agent<br/>yields typed dicts"]

    subgraph SRV["Server — helpers/chat_turn.py (both scopes)"]
        direction TB
        S1["segments_list = []"]
        S2["on segment_tool_call:<br/>close trailing text, append tool segment"]
        S3["on segment_tool_result:<br/>find FIRST not-done match by name → break"]
        S4["ui_payload = {kind:'agent_segments', segments, elapsed_s}"]
        S5[("persisted to<br/>ui_payload column")]
        S1 --> S2 --> S3 --> S4 --> S5
    end

    subgraph CLI["Client — app_state.js"]
        direction TB
        C1["onAgentStart: segments = []"]
        C2["onSegmentToolCall:<br/>close trailing text, push tool segment"]
        C3["onSegmentToolResult:<br/>.map() completes EVERY not-done match"]
        C4["applyStreamDone → _finalizeStreamedMessage:<br/>m.ui = {kind:'agent_segments', segments, elapsed_s}"]
        C1 --> C2 --> C3 --> C4
    end

    SA --> SRV
    SA -->|"_sse over the wire"| CLI

    S5 -->|"reload → hydrateChatCache<br/>ui_payload → m.ui, segments = null"| R
    C4 --> R

    R["<b>AgentMessageBubble</b><br/>⚠ both paths must produce<br/><b>byte-identical</b> structures"]

    style R stroke-width:3px
```



The live view comes from the client's construction. The reloaded view comes from the server's. **If the two ever disagree, a conversation renders one way while you watch it and a different way after refresh** — a bug that is invisible in development, since you rarely reload mid-conversation, and obvious to users.

### Current status: they agree

Verified field by field while writing this document. Both produce:

```json
{"kind": "agent_segments",
 "segments": [
   {"type": "text", "content": "...", "done": true},
   {"type": "tool", "name": "tool_search_studies_call_a3f91c", "label": "...",
    "args": {...}, "done": true,
    "result": {"label": "...", "detail": "...", "ui_payload": {...}}}],
 "elapsed_s": 12}
```

Same keys, same nesting, same types — including `args`, which is easy to omit on the persistence side and would silently disable the tool card's argument panel after reload. `elapsed_s` is the one value each side measures for itself: the server from the start of the turn (`chat_turn.py :: _segments_payload`), the client from `m.startedAt`. A reloaded "Worked for Ns" can therefore differ from the live one by a few seconds.

What the two do not share is step nodes. The live timeline shows them (from `m.steps`), but neither side puts them in the segment array, so they are missing after reload (TKT-079).

### One latent asymmetry

The two implementations of `segment_tool_result` are **not** semantically identical:

```python
# server: completes the FIRST match, then stops
for seg in segments_list:
    if seg["type"] == "tool" and seg["name"] == event["name"] and not seg["done"]:
        seg["done"] = True; seg["result"] = {...}
        break
```

```js
// client: completes EVERY match
segs = segs.map(s =>
  s.type === 'tool' && s.name === name && !s.done ? {...s, done: true, result} : s)
```

With two not-done segments sharing a `name`, the server would complete one and the client both — and the persisted and live renders would diverge.

> **The invariant that makes these equivalent:** the synthetic `name` is suffixed with the provider's call id, so **no two live tool segments ever share a name**. With at most one match, first-match and every-match are the same operation.
>
> This holds today. It would break if tool naming were changed to drop the call-id suffix, or if the same tool were invoked twice concurrently within one assistant turn. The [search budget](05-agent.md) reduces the exposure but does not eliminate it — nothing prevents the model from requesting two `get_study_report` calls in a single turn, and the current loop executes them sequentially, which is what keeps this safe.
>
> Making the client `break` on first match would remove the dependence on that invariant, at no cost.



### If you change this, change both

A checklist, because the compiler cannot help here:

1. `backend/helpers/chat_turn.py :: stream_chat_turn` — the `segments_list` assembly and the persisted `ui_payload`, shared by both chat routes.
2. `frontend/js/app_state.js :: onSegmentToolCall`, `onSegmentToolResult`, `onTokenAgent`.
3. `frontend/js/app_state.js :: applyStreamDone` — the freeze into `m.ui`.
4. `frontend/js/app_state.js :: hydrateChatCache` — the `ui_payload` → `ui` copy.
5. `frontend/js/agent_timeline.js :: AgentMessageBubble` and `frontend/js/components.js :: ToolCallCard` — the consumers. `elapsed_s` (the turn's "Worked for Ns") is the one non-segment field. The backend measures it in `helpers/chat_turn.py`, and the live freeze in `_finalizeStreamedMessage` computes its own from `m.startedAt`.

Then verify by having a real agentic conversation **and reloading the page**, comparing before and after. Nothing else catches this.

> **The missing test.** There is no automated check that the two constructions agree. A parity test — drive `stream_agent` with a recorded event sequence, build the segment array with the server's logic and with a port of the client's, assert deep equality — is the single highest-value test this repo lacks. See [`10-testing.md`](10-testing.md).

---



## Persistence and hydration

An agent turn is saved in two writes, so neither Stop nor an error can lose the user's message (`helpers/chat_turn.py :: stream_chat_turn`):
- **The user row first.** `append_user_message` saves it before the context is built or the LLM runs.
- **The assistant row on success.** Just before `done`, `append_assistant_message` saves it with `ui_payload` set to the segments object (and the tool exchange as `model_transcript`).
- **A partial assistant row on Stop or error.** Stop closes the connection, which raises `GeneratorExit` inside the generator. That handler and the error handler both save whatever text and segments had arrived, if any had.

`/pin` and `/report` turns don't split: the route's `persist` callback writes the user/assistant pair only once they finish, so a Stop or error during one saves nothing.

The frontend independently freezes its own copy (`app_state.js :: _finalizeStreamedMessage`, called by `applyStreamDone`):

```js
const frozen = (m.segments || []).map(s => s.type === 'text' ? {...s, done: true} : s);
next.segments = frozen;
next.ui = { kind: 'agent_segments', segments: frozen,
            elapsed_s: Math.round((Date.now() - m.startedAt) / 1000) };
```

Marking every text segment `done` kills the streaming cursor; copying into `m.ui` produces the shape hydration will later supply.

On reload, `hydrateChatCache` copies each message's `ui_payload` into `ui` (leaving `ui_payload` in place) and **sets** `segments: null` — so hydrated messages take the `m.ui.segments` fallback path described above. It is a no-op if the chat is already cached, so history is fetched once per chat per session.

`done` also carries the chat title and the authoritative pinned-study list, which are reconciled into local state without a refetch. The server sends the list as `pinned_studies` (ids) and `pinned_study_meta`, but only for `/pin` turns and agent turns that produced segments. The client keys on `pinned_study_meta`: when it is absent, existing pins are left untouched rather than cleared — the distinction between "no pins" and "not reported" is preserved.

The title itself starts as a fast, deterministic truncation of the first message; a background thread (`helpers/chat_title.py`) generates a real title from it during that same turn, and `helpers/chat_turn.py` joins that thread — for at most 5s — right before building the `done` payload, so the LLM title can ride along on the same frame instead of requiring a second round trip. If the join times out, `done` reports the provisional truncation instead, and the LLM title (if it lands afterward) surfaces only on the next reload or chat-list fetch.

One other `ui.kind` value round-trips through the same mechanism: `samples_report` (a study report bubble). `systems_status` does not: the browser builds it from `GET /systems` when you type `/systems`, and it is never persisted, so it is gone after a reload.

---



## The context limit (added 2026-10-08)

A chat can outgrow its model's context window three ways, and each has its own answer.

**Between turns: compaction.** Before each agent turn, `helpers/chat_history.py :: prepare_history` estimates what the replayed history costs (characters ÷ `CHARS_PER_TOKEN`, 3.5). It compacts when history plus the system prompt and study context pass `context_budget_chars(model)` minus a reserve of `HISTORY_COMPACTION_RESERVE_TOKENS` (16,384) for the turn's own growth.
- **What compaction does:** older turns are summarized by the chat's own model (`summarize_turns`), while the newest `HISTORY_KEEP_VERBATIM_TOKENS` (20,000) stay verbatim.
- **Where the summary goes:** it is saved on the chat (`compaction_summary`, `compacted_through_id`) and rides in the system message as `EARLIER CONVERSATION (compacted summary)`.
- **On the wire:** a paired `compaction` step.

**Within a turn: compact and retry once.** Nothing above shrinks a turn while it runs, so one request can still be rejected as too long. Typical causes are pinned reports in the system message, this turn's own large tool results, or sample metadata that takes more tokens than the estimate. The provider rejects such a request before anything streams.
- **Retry:** `helpers/context_fit.py :: OverflowGuard` (around every LLM call in both agent loops) recognizes the rejection (`llm_helpers.is_context_overflow`), runs `recover()` once, and calls again. A paired `context_fit` step ("Context full for {model} — compacting the conversation…") shows it.
- **Stages,** each running only while the request is still over target:
  1. **Autocompact:** the replayed turns are summarized as above, keeping a quarter of the usual verbatim window, and the result is persisted, so the next turn starts from it too. If the summarizer itself fails, the earlier conversation is left out with a note instead.
  2. **This turn's tool results** are cut to `TRANSCRIPT_TOOL_RESULT_CHARS` (2,000).
  3. **The study context** in the system message is cut to fit.
- **The target:** the window minus room for the reply, in real tokens. The rejection usually states the counts, which give that request's own chars-per-token ratio (2.5 is assumed when it doesn't).
- **When it still fails:** a second rejection propagates, and `friendly_llm_error` says: "This conversation is too long for {model}, even after compacting. Start a new chat (pin the studies you need), or switch to a model with a larger context window." Before this change, Claude reported a too-long request as "currently unavailable — check your ANTHROPIC_API_KEY".

**Seeing it: the context bar.** After every LLM call, the agent yields `context_usage` (`helpers/context_usage.py :: measure`) with the request's tokens split by part:

| Part | What it counts |
|---|---|
| `system` | the system prompt |
| `tools` | the tool schemas offered on that call |
| `studies` | the study context: pinned reports, project studies |
| `summary` | the compacted earlier conversation |
| `conversation` | earlier turns replayed verbatim, with their tool exchanges |
| `turn` | this message (with any slash hint) and this turn's tool calls and results |

- **How it is counted:** parts are estimated from characters, then scaled to the provider's own input-token count when the stream reports one (`measured`).
  - Anthropic: `message_start` usage.
  - NRP: `stream_options.include_usage`. A model that rejects it can be flagged `"stream_usage": False` in `MODEL_METADATA`.
- **The payload also carries:**
  - the model's `window`;
  - `compact_at`, where between-turn compaction roughly begins;
  - every allowed model's window (`windows`).
- **Where it is kept:** `chat_turn.py` forwards each event and saves the turn's last one on the chat (`context_usage` column), on success or error. The chat GETs return it, so a reopened chat shows it.
- **In the browser:** `js/context_bar.js` renders it before the model chip. See [`08-frontend.md`](08-frontend.md).

---

## Cancellation

`abortRef` holds the in-flight stream's `AbortController`. The composer's Stop button (`stopGenerating`) aborts it, and so does unmount. `sendMessage` also aborts any previous controller at the top, but its `sending` guard means a second message can't be sent while a stream is running. `parseSSE` checks the signal each loop iteration and stops reading. `AbortError` is filtered out of error reporting, since a deliberate cancel is not a failure.

The stream ends without a `done` event, so the abort path finalizes the message itself: the `AbortError` catch in `sendMessage` runs `patchLast(chatId, _finalizeStreamedMessage)`, which clears `isStreaming` and freezes whatever segments had arrived. On the server, the closed connection saves the partial turn (see [Persistence and hydration](#persistence-and-hydration)).

---

*See also:* [`05-agent.md`](05-agent.md) *for what produces these events ·* [`appendix-c-agent-tools-and-sse.md`](appendix-c-agent-tools-and-sse.md) *for exact payload shapes ·* [`08-frontend.md`](08-frontend.md) *for the render layer ·* [`10-testing.md`](10-testing.md) *for the missing parity test.*