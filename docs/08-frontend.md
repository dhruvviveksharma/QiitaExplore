# 08 — Frontend

*How a browser turns thirty-nine unbundled script tags into an application, why one hook holds all the state, and the two things this design cannot do.*

Prerequisites: [`06-streaming-and-chat.md`](06-streaming-and-chat.md) — the SSE event protocol and the segment model. This chapter deliberately does not re-derive them.

---

## No build step

There is no bundler, no `package.json`, no `node_modules`, and no compile artifact. `frontend/index.html` loads React 18 UMD, `marked`, `DOMPurify`, and `@babel/standalone` from CDNs, and then lists every application file as a `<script type="text/babel">`. Babel transpiles the JSX **in the browser, on every page load**.

```html
<script crossorigin="anonymous" src="https://unpkg.com/@babel/standalone@7.23.10/babel.min.js"
        integrity="sha384-…"></script>
<script type="text/babel" src="js/utils.js?v=15"></script>
<script type="text/babel" src="js/icons.js?v=5"></script>
<!-- … thirty-seven more … -->
```

**Pinned, with SRI, under a CSP** (since 2026-10-12, because this page takes Qiita passwords). Each CDN script is an exact version — React and ReactDOM 18.3.1, marked 15.0.12, DOMPurify 3.2.4, `@babel/standalone` 7.23.10 — with an `integrity="sha384-…"` hash and `crossorigin="anonymous"`, so a CDN file that changes fails to load instead of running. A `Content-Security-Policy` meta tag limits the page to `default-src 'self'`, `script-src 'self' https://unpkg.com https://cdn.jsdelivr.net 'unsafe-eval' 'unsafe-inline'`, `connect-src 'self' http://127.0.0.1:* http://localhost:*` (loopback only for local dev against a tunneled backend), `style-src 'self' 'unsafe-inline' https://fonts.googleapis.com` and `font-src https://fonts.gstatic.com` (Google Fonts), `img-src 'self' data:`, `object-src 'none'`, `base-uri 'self'`, `form-action 'self'`. The pinned, SRI-checked scripts are the main protection; the CSP is defense in depth. Babel standalone needs `'unsafe-eval'` and inline scripts, so the CSP does not stop injected script, and while `connect-src` keeps `fetch`/XHR on the page's own origin, injected script could still leave by navigation. `frame-ancestors` is ignored in a meta CSP; the proxy has to send it as a header ([`../DEPLOYING.md`](../DEPLOYING.md)). **Bumping a CDN version means recomputing its `integrity` hash**, and adding a new external host means editing the CSP.

There are no ES modules. No file has an `import` or an `export`. Every function, every constant, and every component lands in one shared global lexical scope, and each file reaches the previous file's definitions by name.

**What this buys.** QiitaExplore is a research console for a small group, served as static files by nginx (production) or a Live Server extension (development). Editing `app_render.js` and hitting reload is the entire iteration loop. There is no watch process to keep alive, no dependency tree to resolve, no lockfile to reconcile, and nothing to install before a new person can change the UI. For a tool with this deployment story, that is a real reduction in operational surface.

**What it costs.** About 8,400 lines of JSX (the 39 files under `js/`, `js/hooks/` included) are parsed and transpiled client-side on every cold load, before the first paint. There is no type checking, no linting, no tree shaking, and no minification — the browser downloads the source as written, comments included. A syntax error in any one file surfaces as a runtime console error at load time rather than at edit time, and because the files share a global scope, that error can leave later files' globals undefined in ways that look like unrelated component crashes.

**The exit.** TKT-020 proposes an *optional* production precompile: a `build.sh` running `@babel/cli` over `frontend/js/` into a single hashed bundle, selected by a separate `index.prod.html`, with the no-build development path left exactly as it is. It is explicitly additive. Nobody has to install anything to keep working the way they work today. See [`11-roadmap.md`](11-roadmap.md).

### The API base, and why `127.0.0.1`

`frontend/js/utils.js` reads a `<meta name="api-base">` tag from `index.html` at load time and falls back to a relative `/api` if the tag is absent. The committed `index.html` has the tag only as a commented-out example, so the relative default is what ships:

```js
const API = document.querySelector('meta[name="api-base"]')?.content || '/api';
```

The relative default resolves against whatever origin actually served the page, so it works unmodified behind any same-origin proxy — production nginx, a Cloudflare Tunnel, or anything else that serves the frontend and proxies `/api/` from one hostname. Nothing in the frontend needs to know the deployment's hostname or port.

The meta tag exists only as an **override**, for the one case the relative default cannot cover: local dev where the frontend and backend are *not* same-origin — a static file server on one port, the API reached through a separate loopback SSH tunnel on another. That case needs an explicit absolute URL, and the host in that URL is load-bearing. **A browser treats** `127.0.0.1` **and** `localhost` **as different sites.** The session cookie set by `POST /api/auth/login` is `SameSite=Lax`. If the page is served from `127.0.0.1` and the override says `localhost`, every authenticated fetch becomes cross-site, the cookie is withheld, and the application presents as permanently logged out with no error message that points at the cause. Both sides must agree, which is also why a development SSH tunnel of this kind is specified as `ssh -L 127.0.0.1:5001:localhost:5001` and why that exact origin must appear in barnacle's `QIITA_EXPLORE_ALLOWED_ORIGINS` — login also refuses any `Origin` not in that list (or equal to `QIITA_EXPLORE_PUBLIC_ORIGIN`). The CSP's `connect-src` allows loopback on any port for the same reason.

**Why relative-by-default, not a hardcoded host with a revert TODO.** The previous design hardcoded an absolute dev URL as the committed default, in *two* independent places (this meta tag and a matching JS fallback in `utils.js`), each carrying its own `// TODO: revert to port 5001 before committing to master`. Both TODOs went stale and shipped to `master` unreverted — twice. Worse, even a correctly-reverted absolute `127.0.0.1:5001` default only works for a browser on the same machine as the tunnel; it silently breaks for anyone reaching the app through a public hostname, which defeats the point of a Cloudflare Tunnel or any other real deployment. Making the safe, portable behavior (relative) the default and the narrow, host-specific behavior (absolute) an explicit opt-in removes the whole class of bug — there's no longer a value that must be remembered to change before a commit.

---



## Load order is the dependency graph

With no module system, **the order of the script tags in** `index.html` **is the only thing enforcing dependencies.** Moving a tag up or down can be a breaking change. Several files carry a header comment naming the globals they expect to already exist — `frontend/js/study_modal.js` and `frontend/js/merge_tree.js` both open with one.

The single most consequential line in the whole frontend is the first line of `frontend/js/utils.js`:

```js
const { useState, useEffect, useRef, useMemo, useCallback } = React;
```

That one destructure is why every later file can call `useState(...)` bare, without a `React.` prefix and without importing anything. It is also why `utils.js` must load first. (There are no `React.useState` calls. A few hooks are still written with the prefix: `React.useRef` in `SamplesBrowser` and `hooks/useColumnResize.js`, which works identically and is harmless inconsistency, and `React.useLayoutEffect` in `artifact_network.js`, a hook the destructure doesn't include.)

```mermaid
flowchart LR
    U["<b>utils.js</b><br/>React hooks · API · apiFetch<br/>fetchStudyDetail · parseSSE"]

    subgraph P["primitives"]
        direction TB
        I["icons.js"]
        L["loaders.js"]
    end

    A["auth.js<br/>useAuth · LoginScreen"]
    C["components.js<br/>shared components<br/>SLASH_COMMANDS · model lists"]
    SC["study_card.js<br/>StudyCard"]
    H["hooks/<br/>useModelSelection.js"]
    S["app_state.js<br/><b>useAppState()</b>"]
    R["app_render.js<br/><b>renderApp(s)</b>"]

    subgraph M["merge feature (order matters within)"]
        direction TB
        MA["merge_artifacts.js"] --> MT["merge_tree.js"]
        MT --> MD["merge_detail.js"]
        MD --> MW["merge_workspace.js"]
        MW --> AN["artifact_network.js<br/>ArtifactNetwork"]
    end

    subgraph G["aggregation feature (order matters within)"]
        direction TB
        FM["fastq_manifest.js"] --> AD["aggregation_detail.js"]
        AD --> AG["aggregations.js"]
        AG --> SA["study_actions.js<br/>StudyActions"]
    end

    SM["study_modal.js"]
    SD["study_detail.js<br/>StudyHeader · StudyDetailBody · StudyPage"]
    AP["app.js<br/>App · createRoot"]

    U --> P --> A --> C --> SC --> H --> S --> R --> M --> G --> SM --> SD --> AP
```



Arrows read *"defines globals consumed by"*. The chain is close to linear because the load order is literally sequential; the merge files form a sub-chain of their own (`merge_artifacts.js` defines `prepReachableSet`, `filterGraphByPrep`, `FileLink`, `FlagList` and `ArtifactOutputsView`; `merge_tree.js` defines `jobLabels` / `jobVariants`; `artifact_network.js` consumes them plus `SamplePeek` from `merge_detail.js`, and `study_detail.js` consumes `ArtifactNetwork`).

The diagram shows the main files only; the inventory below lists all of them. Order matters for code that runs when a file loads. A name used inside a function body is looked up when the function runs, after every file has loaded, which is why `study_modal.js` can use `StudyHeader` from `study_detail.js`, a later file.

### File inventory


| File                                     | Lines | Purpose |
| ---------------------------------------- | ----- | ------- |
| `frontend/index.html`                    | 90    | Script tags, CDN dependencies (pinned, SRI), CSP meta, `api-base` note, cache-bust versions |
| `frontend/style.css`                     | 1980  | Every style in the application. Tokens, layout, dark theme |
| `frontend/js/utils.js`                   | 218   | Global hook destructure, `API`, `apiFetch`/`apiJson`/`apiPost`/`apiPatch`/`apiDel`, CSRF token, `setUnauthorizedHandler`, `renderMarkdown`, `pinChipLabel`, `fetchStudyDetail`/`prefetchStudyDetails`/`clearStudyDetailCache`, `fetchStudyHeader`, `parseSSE` |
| `frontend/js/icons.js`                   | 112   | Nine inline SVG components (`DotsIcon`, `ChevronIcon`, `ExpandCompressIcon`, `MergeIcon`, `SunIcon`, `MoonIcon`, `PinIcon`, `CopyIcon`, `CheckIcon`) |
| `frontend/js/hooks/useDropdown.js`       | 89    | `useDropdown(computePos, {hoverClose})` — open state, positioning and dismissal for every custom dropdown (CLAUDE.md's Dropdown UI pattern): the panel is `position: fixed` at coordinates from the trigger's own rect, so a scrolling ancestor can't clip it, and is styled with `.cr-menu` / `.cr-menu-item`. Loads before `components.js`, whose `ChatRowMenu` uses it |
| `frontend/js/loaders.js`                 | 168   | Canvas-drawn loading animations (`InfinityLoader`, `WreathLoader`) |
| `frontend/js/auth.js`                    | 304   | `useAuth`, `LoginScreen` (one card per enabled login: `QiitaLogin`, classic-Qiita email + password; `MiintLogin`, qiita-miint login link + `qk_` token), `AccountBar` |
| `frontend/js/hooks/useInputHistory.js`   | 84    | `useInputHistory(name, {transcript, resetKey})` — ↑ / ↓ recall like a shell. In a chat the composer walks that chat's own saved messages (raw text, as typed: optimistic messages keep `sent`), restarting on a chat switch; the Browse bar and the composer before a chat exists walk the last 50 entries kept in `localStorage` (`qe-history:<name>`) |
| `frontend/js/context_bar.js`             | 83    | `ContextBar` — before the model chip: how full the chat's last request was, one colored segment per part, click for the breakdown (`useDropdown` panel). From the `context_usage` SSE event / the chat GET's `context_usage` (`chatCache[chatId].contextUsage`); after a model switch, rescaled to the new window until the next reply |
| `frontend/js/hooks/useOutsideClose.js`   | 25    | `useOutsideClose(onClose, ignoreSelector)` — closes an always-open panel (the model picker) on a mousedown outside it |
| `frontend/js/components.js`              | 813   | Shared components — samples browser, `SampleFieldsCard`, prep/artifact tables, `ToolCallCard`, model picker, slash menu |
| `frontend/js/agent_timeline.js`          | 85    | `AgentMessageBubble`: an agent reply's timeline ("Working · Ns" / "Worked for Ns" header, a node per step and tool call joined by a rail, folds when done), then its answer. Styles in `agent_timeline.css` |
| `frontend/agent_timeline.css`            | 31    | `AgentMessageBubble`'s timeline: the header, a node per step and tool call, the rail (sibling of `style.css`, same reason) |
| `frontend/js/prep_samples.js`            | 92    | `PrepGroupedSamples` — **Group by prep**: one collapsible group per prep (`/sample-preps`), each loading its samples on first open (`/preps/<pid>/samples`), with the clicked sample's metadata in a pane to the right. Styles in `frontend/study_detail.css` |
| `frontend/js/hooks/useModelSelection.js` | 30    | Model choice with per-chat and global `localStorage` persistence |
| `frontend/js/hooks/useUrlSync.js`        | 101   | `useUrlSync` plus the pure `hashToView` / `viewToPath` / `parseHash` / `buildHash` — hash routing for `view` and the study modal (see "URL routing" below) |
| `frontend/js/hooks/useScrollCollapse.js` | 27    | Collapses the chat topbar on scroll-down, expands on scroll-up or at the top |
| `frontend/js/hooks/useColumnResize.js`   | 30    | `useColumnResize(defaults)` — drag-to-resize table columns (the Sample Aggregation sample table); widths live in component state only |
| `frontend/js/browse_filters.js`          | 193   | Browse facet filters — `useBrowseFilters`, `FacetMultiSelect` (multi-select `useDropdown`), `YearRangeSlider`, `BrowseFilterBar` |
| `frontend/browse_filters.css`            | 83    | Styles for the above (kept out of `style.css`, which is over the line cap) |
| `frontend/js/search_results_panel.js`    | 141   | `SearchResultsPanel` — the right-hand drawer a search tool's **View all →** opens, studies in relevance order (100 at a time). Resizable from its left edge (drag, or ← / → on the focused edge; 320px up to what leaves the chat 360px; remembered in `localStorage` `qe-results-panel-width`). Publishes `--drawer-space`, which `style.css` uses for `.main.merge-open`'s padding and the study modal's `.with-drawer` offset (both default to 430px for the merge panel) |
| `frontend/search_results.css`            | 41    | The drawer's card grid — `auto-fill` columns of at least 260px (rank + the 220px `InlineStudyCard`): a column is added as soon as one more fits; in between, cards grow with the drawer up to +25% (275px) and stay centered, extra width shared around them — and its resize handle |
| `frontend/aggregations.css`              | 141   | Sample Aggregation tab styles (sibling of `style.css`, same reason) |
| `frontend/js/study_card.js`              | 41    | `StudyCard` — the study card shared by the Browse grid and the Sample Aggregation tab |
| `frontend/js/app_state.js`               | 1052  | `useAppState()` — the whole application state and every action |
| `frontend/js/app_render.js`              | 862   | `renderApp(s)` — sidebar, topbar, browse grid, chat transcript, composer |
| `frontend/js/merge_artifacts.js`         | 362   | Artifact graph filtering, BIOM cards, pipeline breadcrumb, global BIOM selector |
| `frontend/js/merge_tree.js`              | 301   | Provenance forest — org-chart and indented-list renderers (Merge panel); `jobVariants` / `jobLabels` name sibling jobs that run the same command |
| `frontend/js/merge_detail.js`            | 404   | Study summary card, sample peek, merge preview/validation, job status and history |
| `frontend/js/merge_workspace.js`         | 438   | `MergeWorkspacePanel`, `MergeStudySlot`, `MergesTab` |
| `frontend/js/artifact_network.js`        | 320   | `ArtifactNetwork` — the study view's Qiita-style left-to-right processing chart (artifact triangles, job circles; click a node for its files or parameters; archived artifacts hidden). Opens fitted to the whole graph; wheel zooms at the cursor, drag pans. In a chat reply (`zoomNeedsModifier`) only Ctrl/⌘ + wheel or a pinch zooms; `showPaths` lists a node's files as `FilePathRow`s (download, type, full path + copy). Styles in `frontend/artifact_network.css` |
| `frontend/artifact_network.css`          | 66    | `ArtifactNetwork`'s chart (sibling of `style.css`, same reason) |
| `frontend/js/fastq_manifest.js`          | 39    | `FastqManifestSection` — per-artifact QIIME2 manifest download; hidden from the study view for now (2026-10) |
| `frontend/js/aggregation_detail.js`      | 403   | `AggregationDetail` (card grid, Data type / Processing pickers via `FacetMultiSelect`, xlsx + CSV links), `AggregationSampleTable` (paged checkboxes, Data type column, Show filter), `SampleMetadataPane` |
| `frontend/js/aggregations.js`            | 229   | `useAggregations` (incl. `setStudyFileFilter`; `addStudy` takes an optional `file_filter`), `AggregateCardButton` (Browse "+ Aggregate"), `AggregationsTab` shell |
| `frontend/js/study_actions.js`           | 31    | `StudyActions` — the study action row (Pin / Add to Project, + Aggregate, + Merge) shared by Browse cards and the study modal header |
| `frontend/js/study_modal.js`             | 279   | `StudyModal` — the overlay shell (scroll-to-expand, expand button opens the study page) plus the add-to-project / add-to-merge bars |
| `frontend/js/prep_search.js`             | 81    | `PrepSearch` — the prep search above Prep Templates and in Prep tree: digits list the preps whose ID starts with them; ↓ / ↑ highlight, Tab or Enter complete and select (the first match when none is highlighted), Escape closes. A `useDropdown` panel, rows pick on mousedown. Styles in `frontend/study_detail.css` |
| `frontend/js/study_detail.js`            | 218   | `StudyHeader`, `StudyDetailBody`, `StudySamplesSection`, `PrepTemplatesSection`, `StudyOutputs` (the "Prep tree" section), `StudyPage`, `sampleFieldsFetcher` — the study view shared by the modal, `#/studies/<id>` and the chat widgets. Styles in `frontend/study_detail.css` |
| `frontend/study_detail.css`              | 62    | The study view shared by the modal and `StudyPage`, and the grouped-samples split; undoes `.modal-card`'s overlay-only parts on the page |
| `frontend/js/chat_slash.js`              | 53    | `STUDY_SLASH_COMMANDS` (`/preps /graph /files /aggregate /aggregations`) and `parseStudySlash` → `force_tool` |
| `frontend/js/chat_study_widgets.js`      | 279   | `ChatStudyWidget` and one widget per study-tool payload kind (`STUDY_WIDGET_KINDS`), `chatWidgetCtx(s)`, the "Which study?" picker. Styles in `frontend/chat_widgets.css` |
| `frontend/chat_widgets.css`              | 137   | The chat's study widgets (`chat_study_widgets.js`, `chat_aggregate_widget.js`) |
| `frontend/js/chat_aggregate_widget.js`   | 224   | `AggregationProposalCard` (confirm card for a saved aggregation), `ChatAggregationUpdate` (an add to this chat's aggregation, with Undo), `AggregationSavedWidget`, `AggregationListWidget` |
| `frontend/js/chat_aggregation_bar.js`    | 47    | `ChatAggregationBar` — this chat's temporary aggregation above the composer: study chips, View, CSV / xlsx, Save as…, Clear |
| `frontend/js/chat_workspace_widget.js`   | 81    | `WorkspaceUpdateCard` — `add_to_workspace` / `create_workspace`: added and skipped studies, Undo (removes them, and a just-created empty workspace), Open workspace. Syncs the sidebar once on mount through `ctx.workspaces` (`app_state.js`) |
| `frontend/js/chat_export_widget.js`      | 56    | `TableExportCard` — `export_table`: a five-row preview and CSV / TSV links to `/api/chat-exports/<id>.<ext>`; an aggregation export links that aggregation's own export route |
| `frontend/js/app.js`                     | 47    | `App` (auth gate), `AuthenticatedApp`, `ReactDOM.createRoot` |




### Cache busting is manual

Every script tag carries a hand-maintained query string — `js/app_render.js?v=54`, `style.css?v=72`. The version numbers are unrelated to each other and are bumped by whoever edits the file.

The failure mode is the obvious one, and it is worth naming because it costs debugging time: **if you change a file and forget to bump its `?v=`, returning users keep running the cached old copy.** Your machine, which reloaded during development with the cache disabled, shows the fix working. Theirs does not. The symptom is a bug report describing behaviour that no longer exists in the source, and the first diagnostic step is a hard reload rather than a code read. There is no automation guarding this — no content hash, no build step to compute one — which is one more thing TKT-020 would incidentally fix.

---



## State: one mega-hook

`frontend/js/app_state.js :: useAppState` is the entire client state layer. It is one function, it calls 47 `useState` hooks and five `useRef`s, and it returns a flat object of **128 keys**: setters, values, refs, action functions, and memoised derived values, all in one namespace.

There is no context provider, no reducer, no store library, and no state colocation. `frontend/js/app_render.js :: renderApp` opens by destructuring 127 of those 128 keys in one statement and threads them down as props.

The buckets, roughly:


| Bucket        | Representative keys                                                                                                |
| ------------- | ------------------------------------------------------------------------------------------------------------------ |
| Projects      | `projects`, `projLoading`, `openProjId`, `openProject`, `projInnerTab`, `projDetailLoading`                        |
| Navigation    | `view`, `sidebarCollapsed`, `topTitle`                                                                             |
| Chats         | `chatCache`, `globalChats`, `chatLoading`, `activeMsgs`, `showArchivedGlobal`, `archivedGlobalChats`               |
| Browse/search | `query`, `results`, `searching`, `searched`, `deepSearching`, `sqlQuery`, `showSql`, `bf`, `displayStudies`       |
| Composer      | `input`, `sending`, `compErr`, `slashMatches`, `slashIndex`, `slashDismissed`, `canSend`, `taRef`                  |
| Model         | `selectedModel`, `showModelPicker`, `anthropicKeySet`                                                              |
| Merge         | `mergeWorkspaceId`, `showMergePanel`, `pendingMergeStudy`                                                          |
| Modal         | `modalStudy`, `modalDetail`, `modalDetailLoading`                                                                  |
| Presentation  | `theme`                                                                                                            |


**Why it works at this size.** Every action needs several of these at once, and most of them are genuinely global — `view` and `chatCache` and `openProject` are read by the sidebar, the topbar, the transcript, and the composer simultaneously. Splitting them into providers would mean either a provider per bucket with cross-bucket actions reaching through several `useContext` calls, or one provider holding the same object, which is what already exists minus a layer. There is exactly one consumer (`renderApp`), so prop drilling is one level deep. The pattern is legible: to find where anything is set, open one file and search.

**What it costs.** `useAppState` is called from `AuthenticatedApp`, which renders `renderApp(s)` — so **any state change anywhere re-renders the entire application tree.** Typing one character into the composer updates `input`, which re-renders the sidebar, the study grid, and every message in the transcript. React's reconciler makes this survivable rather than free, and it becomes measurable in long chats with many rendered `SamplesReportBubble` sections. Memoisation at the component level is limited to two places: `ToolCallCard` is wrapped in `React.memo` with a custom comparator (`toolCardPropsEqual`, below), and `MarkdownText` (`components.js`) caches its rendered HTML with `useMemo`, so a re-render doesn't re-parse and re-sanitize every message's markdown.

The secondary cost is that a 128-key return and a 127-key destructure must be kept in agreement by hand. They currently are: one key, `workspaces`, is returned but not destructured, because `chatWidgetCtx(s)` reads it as `s.workspaces`; nothing is destructured that is not returned.

**The exit** is TKT-036, which proposes splitting `app_state.js` into `sse_helpers.js`, expanded `loaders.js`, `search_helpers.js`, and `chat_actions.js`, leaving a ~200-line hook. Some of the groundwork has already landed — `useModelSelection` was extracted (TKT-033), and the project-chat and global-chat `sendMessage` branches were deduplicated behind a shared `streamChat`. The file split itself is unstarted, and `app_state.js` remains over the repo's 750-line cap at 1052.

### `chatCache`

One object, keyed by chat ID, holding every chat opened this session:

```js
chatCache[chatId] = {
  messages,               // [{role, content, isStreaming, steps, segments, ui, …}]
  title,                  // string; also mirrored into the sidebar list
  pinnedStudyMeta,        // [{study_id, study_title}] — server-authoritative after each turn
  totalStudiesInProject,  // for the "N of M studies in context" hint
  contextUsage,           // the last request's context_usage, for the context bar
}
```

Both project chats and global chats share this one map, keyed by chat ID alone, which is why `view` has to carry `projId` separately — the cache cannot tell you which project a chat belongs to.

Studies staged with **+ Pin** in Browse, before any chat exists, live in `ctxStudies` (app state, not a cache field). They don't stay client-side: when the first message creates the chat, `pinStagedStudies` POSTs each one as a real pin, one request at a time because the server enforces the 10-pin cap per request. They then survive a reload like any other pin.

---



## Routing that isn't

Navigation is a tagged union in a single state variable:

```js
{ type: 'browse' }
{ type: 'aggregations' }                   // the Sample Aggregation tab
{ type: 'study', studyId }                 // the full study page; with fromModal: true, its Back is history.back()
{ type: 'merges' }                         // only when SHOW_MERGES is true, and it is false
{ type: 'project-chat', projId, chatId }   // chatId may be null
{ type: 'global-chat',  chatId }           // chatId may be null
```

`renderApp` switches on `view.type` and the derived `isChat` flag. That is the whole router.

```mermaid
stateDiagram-v2
    [*] --> browse: page load with no hash<br/>(otherwise the view the hash names)

    browse --> aggregations: topbar nav
    aggregations --> browse: topbar nav

    browse --> global_chat: sendMessage()<br/>creates a chat first
    browse --> project_chat: sidebar chat click
    browse --> global_chat: sidebar global-chat click

    project_chat --> project_chat: switch chat
    project_chat --> global_chat: sidebar
    global_chat --> project_chat: sidebar
    project_chat --> browse: logo click
    global_chat --> browse: logo click

    note right of browse
        view <-> hash sync via
        useUrlSync. Reload and
        Back/Forward restore
        the exact view.
    end note
```



The `browse → global-chat` transition is the interesting one. Sending a message from Browse is not a navigation the user asks for: `sendMessage` sees `view.type === 'browse'`, creates a global chat, rewrites `view`, clears `ctxStudies`, and pins the staged studies on the server through `pinStagedStudies` — all before the message itself is sent.

### URL routing

`view` is reflected in the URL via `js/hooks/useUrlSync.js`, following the same load-order-dependent, no-imports pattern as `useModelSelection.js`. Routing is **hash-based**, not `pushState`: production nginx already has a `try_files ... /index.html` SPA fallback, but local dev serves the frontend from a plain static file server (VS Code Live Server / Cursor Live Preview) with no such rewrite rule, so a real path would 404 on direct load there. A hash fragment never leaves the browser, so it behaves identically in both environments with zero server changes.

The hash has two independent parts — a path for `view`, and an optional `?study=<id>` suffix layered on top for the study modal, since studies are global (not owned by a project or chat) and the same suffix works after any path:

- `#/browse` → `{type:'browse'}` (a bare `#/`, no hash, or anything unmatched is treated the same); `#/aggregations` → `{type:'aggregations'}`; `#/merges` → `{type:'merges'}` only if `SHOW_MERGES` is on (it is off, so `#/merges` lands on Browse)
- `#/projects/:projId/chats/:chatId` → `{type:'project-chat', ...}`; `#/chats/:chatId` → `{type:'global-chat', ...}`
- `#/studies/:studyId` → `{type:'study', studyId}` — the full study page (`StudyPage`). The modal's expand button opens it with `fromModal: true` (not part of the hash), so the page's Back is `history.back()` to the modal; opened cold, Back goes to Browse.
- `?study=<id>` appended to any of the above opens that study's modal on top of the backdrop, e.g. `#/chats/abc123?study=104`
- `#/login?next=<hash>` is not a view. While signed out, `app.js` moves the address bar there and keeps the hash you came with in `next`; after sign-in it restores that hash.

`useUrlSync` seeds `view`/`modalStudy`'s initial `useState` from the hash on mount, restores on `hashchange` (Back/Forward and manual edits), and pushes the hash whenever `view`/`modalStudy` change — guarded by comparing full hash strings so the write-effect and the `hashchange` listener don't echo each other into a redundant refetch loop. Chat links are personal deep links only: opening one still goes through the existing session-cookie + `user_id` ownership checks unchanged, so a link only resolves for its owner. Studies have no such restriction (gated only by `is_study_public`), but a link opened cold needs `GET /api/studies/<id>` (`study_routes.py`) to populate title/abstract/PI, since `.../detail` alone doesn't carry that metadata.

---



## The no-refresh pattern

This is the most distinctive idea in the frontend, and it is a stated rule in `CLAUDE.md` rather than an emergent habit.

> **The invariant.** After any mutation, splice the server's response body into local React state. Never re-fetch to discover what changed.

Every mutating endpoint is designed to return the new state of the thing it mutated — the updated project, the created chat, the current pinned-study list. The client's job is to put that where it belongs. The result is that adding a study, creating a chat, deleting a chat, and pinning a study all render instantly, with no spinner and no visible reload of the sidebar. Four examples and the reasoning behind each, then the places where the rule doesn't hold yet.

### 1. `optimisticAppend` — two messages, one setState, zero network

When a message is sent, `frontend/js/app_state.js :: optimisticAppend` pushes **both** the user's message and an empty assistant placeholder into the cache in a single state update, before any request is made:

```js
messages: [
  ...c.messages,
  { role: 'user',      content: userMsg },
  { role: 'assistant', content: '', isStreaming: true,
    steps: [], pendingStep: null, segments: null },
]
```

Both are needed up front. The user's message must appear the instant Enter is pressed. The assistant placeholder must exist before the first SSE frame arrives, because every subsequent streaming update is a mutation of *the last message in the array* — there is no code path that creates the assistant message lazily on first token. It also gives the loading indicator somewhere to live: an assistant message that is `isStreaming` with no content yet renders a loader.

Note the `|| { messages: [], title: truncateTitle(userMsg) }` fallback (`truncateTitle` keeps the first 60 characters). Sending into a chat that is not in the cache creates the entry rather than dropping the message.

### 2. `patchLast` — the smallest possible streaming update

```js
const patchLast = (chatId, fn) =>
  setChatCache(prev => {
    const c = prev[chatId];
    if (!c) return prev;
    const msgs = [...c.messages];
    msgs[msgs.length - 1] = fn(msgs[msgs.length - 1]);
    return { ...prev, [chatId]: { ...c, messages: msgs } };
  });
```

Three properties earn their keep. It is a **functional updater**, so it composes correctly with the dozens of updates a single token stream produces without reading a stale `chatCache` from a closure. It returns `prev` unchanged when the chat is gone — deleting a chat mid-stream is a no-op rather than a crash. And it copies exactly one array and one object per call, leaving every other chat's entry referentially identical, so React can skip them.

Every streaming handler is built on it: token accumulation, step markers, the error path, and the segment builders described in [`06-streaming-and-chat.md`](06-streaming-and-chat.md).

### 3. Creating a chat — seed the cache, then prepend to the list

`createGlobalChatAndSeed` seeds the cache, then prepends the chat to the sidebar list:

```js
const chat = await res.json();
setChatCache(prev => ({ ...prev, [chat.chat_id]: { messages: [], title, … } }));
setGlobalChats(prev => sortChatsForDisplay([chat, ...prev]));
```

`createProjChatAndSeed` only seeds the cache. Its caller `newProjChat` (the **+ New chat** button) then prepends the chat to `openProject.chats`; its other caller, `ensureChatId`, doesn't (see below).

**Seeding the cache first is what makes the subsequent** `setView` **safe.** The moment `view.chatId` points at the new chat, `renderApp` reads `chatCache[view.chatId]` for the title, the pinned-study bar, and the transcript. If the entry did not exist yet, the chat would render as empty-and-unknown for a frame, and `hydrateChatCache` would fire a pointless fetch for a chat the client has itself created and knows to be empty.

Prepending to `globalChats` (or to `openProject.chats`) rather than calling `loadGlobalChats()` is the invariant proper. A re-fetch would work, but it costs a round trip during which the sidebar is stale, and it re-renders the whole list.

Deletion is the mirror image: `delete` the cache key, filter the list, and reset `view.chatId` to `null` if the deleted chat was the one on screen.

### 4. `mutatePin` — optimistic, then adopt or roll back

`pinStudy` and `unpinStudy` both go through `mutatePin`. It patches `pinnedStudyMeta` at once, sends the request, and then either adopts the server's `pinned_study_meta` from the response or restores the list it had before and shows why:

```js
const before = chatCache[chatId]?.pinnedStudyMeta;
patchChat(chatId, optimistic);                       // the chip appears (or goes) on click
try {
  applyPinResult(chatId, await request(base));       // adopt data.pinned_study_meta
} catch (e) {
  patchChat(chatId, () => ({ pinnedStudyMeta: before || [] }));   // roll back
  setCompErr(e.message || failMsg);
}
```

The optimistic step exists for feedback. The reconcile step exists because the server enforces a cap of 10 pinned studies per chat, and it may also have pins the client does not know about. The client's guess is a prediction; the server's list is the truth, and the truth wins as soon as it arrives. A pin that doesn't land comes back as a 409 with the reason (`helpers/request_utils.py :: pin_response`), which `apiJson` throws, so the chip is rolled back instead of staying on screen with nothing behind it.

### Where the rule doesn't hold yet

- **Three paths re-fetch.** `createProject` and `createProjectAndMoveChat` call `loadProjects()` after the POST, and `deleteProject` calls it after the DELETE.
- **Three sidebar mutations leave a list stale until a reload** (or, for a project's list, until the project is reopened):
  - `removeChatFromProject` never adds the chat to `globalChats`, which load only on mount, so it disappears from both lists.
  - `moveGlobalChatToProject` doesn't add the chat to `openProject.chats` when the target is the open project.
  - A project chat created on first send (`ensureChatId` → `createProjChatAndSeed`) is never added to `openProject.chats`.
- **The "Select a chat" placeholder** (`app_render.js:722`) can never render: its condition requires `!isChat`, which is false for every project-chat view. A project view with no chat open shows the composer instead, and sending from it takes the `ensureChatId` path above.

These are tracked in TKT-110.

---



## Lazy fetching and request de-duplication

The Qiita PostgreSQL database is slow enough that avoiding a request is worth real complexity. Three mechanisms do it.

### `hydrateChatCache` — one fetch per chat per session

```js
const hydrateChatCache = async (view, chatId) => {
  if (chatCache[chatId]) return;
  …
};
```

The first line is the whole design. Opening a chat you have already opened this session is free — no request, no loading state, and your scroll position and expanded sections are exactly where you left them. Reopening only re-fetches after a page reload.

`openChat` (behind both `openProjChat` and `openGlobChat`) checks the same condition again before setting `chatLoading`, so the spinner does not flash for a cached chat. On hydrate, persisted `ui_payload` values are copied onto `m.ui` and `segments` is set to `null`. An agent message still renders as `AgentMessageBubble`, from `m.ui.segments`, because the renderer also accepts `m.ui.kind === 'agent_segments'` — see [`06-streaming-and-chat.md`](06-streaming-and-chat.md) for the tri-state.

The guard reads `chatCache` from the render closure, so two clicks on the same uncached chat within one render cycle can start two fetches. Both write the same data, so the consequence is a duplicated request rather than a wrong result.

### `fetchStudyDetail` — a result cache *and* an in-flight cache

`frontend/js/utils.js` keeps two module-scope maps and a generation counter:

```js
const _studyDetailCache    = new Map();  // studyId → resolved detail
const _studyDetailInflight = new Map();  // studyId → pending promise
let _studyDetailGen = 0;                 // bumped by clearStudyDetailCache()
```

The second one is the important one, and the reason it exists is a specific observed pathology. A single agent turn can render several `SamplesReportBubble` components at once, each of which calls `ensureDetail()` on mount for prep and artifact tables. Open the study modal for one of those studies and that is another caller. With only a result cache, all of them would miss simultaneously — the first request has not resolved yet, so there is nothing to hit — and fire N parallel `/studies/<id>/detail` requests for the same study. Each of those runs several dependent queries against a database where a single study's detail can take seconds, against a connection pool of 8 per worker (see [`01-architecture.md`](01-architecture.md)).

Returning the pending promise instead collapses all of them into one request whose result every caller awaits. The in-flight entry is cleared in a `finally`, so a failure does not poison the key.

Two behaviours follow from where the cache write sits:

- **A 404 maps to** `{ isPrivate: true }` rather than throwing. Qiita returns 404 for studies the user cannot see, and that is a legitimate state to render — `StudyDetailBody` shows a "private study" panel instead of an error. It is a normal result, not a failure.
- That mapping happens **before** the `_studyDetailCache.set`, so private studies are never cached and re-request on every open. Errors are likewise uncached, which is correct; the private case is an oversight of the same code path.

Detail can differ per viewer, so one session's copies must not outlive it. `auth.js` calls `clearStudyDetailCache()` on sign-out and when the session is lost: it empties both maps and bumps `_studyDetailGen`, and a reply still in flight from before is handed to its caller but not cached.

`openStudyModal` holds an `AbortController` to guard its `setState` against a stale modal, but does not pass the signal down into `fetchStudyDetail`. That is the right call given the shared cache — aborting a coalesced request would cancel it for every other component awaiting the same promise.

### Lazy sub-section mounts

Detail is not fetched with the thing that might display it. `PrepsTable` and `ArtifactsTable` both take an `onMount` callback and fire it from a `useEffect` with an empty dependency array, and `CollapsibleSection` renders `children` only while open. Together that means a collapsed "Prep Templates" section never mounts its table, so `ensureDetail()` never runs, so no request is made — until you actually expand it. The `detailReqRef` guard inside `SamplesReportBubble` makes the callback idempotent across the two sections that share it.

The same principle is not applied on the merge page, where `MergesTab` fetches full detail for every workspace in parallel on mount and `GlobalBiomSelector` fires one study-detail fetch per workspace study at once on Smart Select (at most five, the workspace cap). That is TKT-012.

---



## Auth in the UI

`frontend/js/auth.js :: useAuth` is a three-state machine over a single `GET /api/auth/me`.

```mermaid
stateDiagram-v2
    [*] --> loading: mount

    loading --> authenticated: 200, not anonymous<br/>setCsrfToken(d.csrf_token)
    loading --> anonymous: 200 + { anonymous: true }
    loading --> anonymous: response not ok or network throw

    authenticated --> anonymous: logout()
    authenticated --> anonymous: any 401 (setUnauthorizedHandler)
    anonymous --> authenticated: LoginScreen — POST /auth/login<br/>or POST /auth/connect succeeds
```

After the initial load, authentication is binary: either the local session is valid and the app opens, or the sign-in screen is shown. There is no "reconnecting" state. For a classic session the backend re-checks the account against classic Qiita every 5 minutes; when that fails (password changed, account gone or unverified) it revokes every session of the account, qiita-miint ones included, and the next request's 401 drops the UI straight to the sign-in screen through the unauthorized handler `useAuth` installs. The same happens when the server switches off the login method a session was made with.

If `/auth/me` fails for any reason (backend down, session expired, a 503 while Qiita's user database has been unreachable for over an hour, etc.), the frontend clears local auth state and shows the sign-in screen. Sign-in failures are shown inside the card that made them, using the server's message (or `Sign-in failed (<status>)`). Classic: 401 (generic "Incorrect email or password."), 403 (verify your email on Qiita first), 429 (with the wait), 503. qiita-miint: 401 (not a `qk_` token, a token qiita-miint rejects, or an email that can't be used), 409 (the email's account belongs to a different qiita-miint account), 502, 503 (qiita-miint unreachable, or the server busy). `/auth/me` always carries `qiita_url`, which the classic card uses for its "Forgot password?" and "Create a Qiita account" links, and `login_methods`.

### The login screen

`LoginScreen` shows one card per method in `login_methods` (both, if the answer had none): "Log in with Qiita" (`QiitaLogin`) and "Log in with Qiita-Miint" (`MiintLogin`), as equal cards side by side — a CSS grid of `repeat(auto-fit, minmax(min(100%, 280px), 380px))` columns, so they stack on a narrow screen, and the gate scrolls when the stack is taller than the viewport. With both shown, a note under them reads "Same email, same account: either way, your workspaces, chats and aggregations are there." `MiintLogin` asks `GET /api/auth/login-url` on mount and links "Open Qiita-Miint login ↗" to the answer (new tab, `rel="noopener noreferrer"`) only if it is an `http(s)://` URL; otherwise the link stays greyed out.

### The ordering guarantee

`frontend/js/app.js` splits the tree in two, and the split exists for one reason:

```js
function AuthenticatedApp({ identity, onLogout }) {
  const state = useAppState();     // ← only reachable once auth resolved
  return renderApp(state, { identity, onLogout });
}
```

`useAppState` fires six requests on mount — `/projects`, `/global-chats`, `/studies/first`, `/settings`, plus `/aggregations` and `/search/facets` from the `useAggregations` and `useBrowseFilters` hooks it calls — and more when the hash names a chat, a project or a study. Because `AuthenticatedApp` is a separate component that `App` returns only in the `authenticated` branch, `useAppState` **is never called at all** in the other three states. Not called-and-discarded; not mounted. React cannot run a hook belonging to a component it never renders.

Doing this with a conditional inside one component would be a Rules-of-Hooks violation. Doing it with an `if (!authenticated) return` guard inside every loader would be six guards to maintain and one to forget. The component boundary makes it structural: none of these requests can fire before there is a session, and a 401 storm on first load is impossible by construction.

### No token storage

Nothing durable is written. There is no bearer token, no `localStorage` entry, no `sessionStorage` entry, and no auth material in any URL.

- **The session** is an `HttpOnly`, `SameSite=Lax` cookie set by `POST /api/auth/login` or `POST /api/auth/connect` — `__Host-qe_sid` when the backend sets `Secure` (production), `qe_sid` in plain-HTTP dev. `apiFetch` sets `credentials: 'include'` on **every** request, so it rides along automatically and no call site does anything auth-specific. Classic login also sets a known-device cookie (`__Host-qe_dev`) that exempts this browser from the login limits for that account; JS never reads either.
- **The CSRF token** lives in a module-scope `let _csrfToken` in `frontend/js/utils.js`, written by `setCsrfToken` from the `/auth/me`, `/auth/login` or `/auth/connect` response body. `apiFetch` attaches it as `X-CSRF-Token` **only** when the method is one of POST, PUT, PATCH, DELETE. A cross-site page can make the browser send the cookie but cannot read the response body that carries the token.
- **Sealed before it leaves the page.** `sealForServer` (`auth.js`) fetches `GET /api/auth/login-key` on each submit and encrypts the payload with Web Crypto: a fresh AES-256-GCM key over the JSON (padded to 1536 characters, so the ciphertext's size doesn't reveal the password's length), the server's one-time challenge as associated data, the AES key wrapped with the server's RSA-OAEP-SHA256 public key. Login and connect bodies carry only `{"envelope": …}`, so Cloudflare and kl-remote never see a password or token readable ([`02-authentication.md`](02-authentication.md#secrets-sealed-in-the-browser)). `postSealed` retries once on a 409 with `expired: true` (challenge ran out, or the key was rotated). Without `crypto.subtle` (a plain `http://` page) nothing is sent; the card shows "Sign-in needs a secure connection — open this page over https://."
- **The password** exists only in `QiitaLogin`'s `useState`. On submit it is copied to a local, cleared from state with `setPassword('')` *before* the request is sent, and sealed and POSTed once — so it is gone from the form whether the login succeeds or fails. It is never put in `localStorage`, `sessionStorage` or a URL, and neither field uses `useInputHistory`. The form is a real `<form method="post">` with `autoComplete="username"` / `"current-password"` so password managers recognize it; `onSubmit` calls `preventDefault()` first, so a native submit can't send the password to the page URL (the CSP's `form-action 'self'` backs that up).
- **The qiita-miint token** exists only in `MiintLogin`'s `useState`, and is handled the same way: trimmed, cleared with `setToken('')` before the request, sealed and POSTed once, never stored or put in a URL. Its field is deliberately `type="text"` (with `autoComplete="off"` and spell-check off), not `type="password"`: a password manager would otherwise offer to save the token as this site's password, or fill the classic password into it. The token is therefore visible on screen while it sits in the field.

Full server-side treatment is in [`02-authentication.md`](02-authentication.md).

---



## Rendering layers

Four tiers, distinguished by what they know about.

`components.js` **— knows nothing about the application.** Everything here takes props and returns markup: `SamplesBrowser`, `PrepsTable`, `ArtifactsTable`, `CollapsibleSection`, `InlineStudyCard`, `SamplesReportBubble`, `SystemsStatusBubble`, `ToolCallCard`, `ToolResultWidget`, `ModelPickerCard`, `PlusMenu`, `SlashCommandMenu`, `PinnedBar`. Several hold their own local state — a filter string, an expanded flag, a split-pane percentage — but none reach into `useAppState`. This is also where two registries live that other files consume by name: `SLASH_COMMANDS` and the `_NRP_MODELS` / `_CLAUDE_MODELS` lists. At 813 lines it is over the repo's 750-line cap (TKT-038).

`app_render.js` **— knows everything, owns nothing.** One function, `renderApp(s)`, that destructures the state object and lays out the shell: sidebar (workspaces, chats, studies), topbar (nav, merge toggle, theme toggle), the browse grid, the chat transcript, the composer, and the two overlays. It holds no state of its own — every value it reads and every handler it calls came in through `s`. It is where the `view` dispatch happens, and where the per-message branch decides between `AgentMessageBubble`, `SamplesReportBubble`, `SystemsStatusBubble`, and the plain markdown bubble. 862 lines, over cap (TKT-037).

**The four** `merge_`* **files — a self-contained feature.** They form their own load-ordered chain and are the only part of the frontend that manages substantial state outside `useAppState`; `MergeWorkspacePanel` runs its own fetches, validation polling, and job status. `app_state.js` holds only the three keys needed to *open* the feature (`mergeWorkspaceId`, `showMergePanel`, `pendingMergeStudy`). The seam is deliberate — merge is reachable both as a full page (`view.type === 'merges'`, rendered `embedded`) and as a slide-over panel from anywhere else, and the same component serves both. Both are switched off for now: `const SHOW_MERGES = false` (`app_state.js`) hides the nav tab, the panel toggle, every **+ Merge** button, `AddToMergeBar` and the `#/merges` route.

`study_modal.js` **— a bridge.** `StudyModal` is presentational, but `AddToProjectBar` and `AddToMergeBar` (shown only when `SHOW_MERGES` is on) each fetch their own list and post their own mutation, because the modal is reachable from contexts that have no relevant surrounding state (an inline study card inside a tool result, for instance). Since 2026-10 the modal is only the overlay: scrolling down auto-expands it to fullscreen (scrolling back up at the top restores it), and the expand button opens the study page instead of toggling fullscreen.

`study_detail.js` **— the study view.** `StudyHeader` and `StudyDetailBody` render the same study in the modal and on `StudyPage` (`#/studies/<id>`, which loads its own header and goes through `fetchStudyDetail`, so coming from the modal costs nothing). Both callers key the body by study id. The page reuses `.modal-card` for its sticky header and section styles; `study_detail.css` undoes the overlay-only parts. Sections, in order:

| Section | Contents |
|---|---|
| Abstract | The abstract, then the PI (name — affiliation) and contact lines. |
| Samples | `SamplesBrowser`, or with **Group by prep** `PrepGroupedSamples`, whose clicked sample's metadata (`SampleFieldsCard`) stays in a pane to the right. |
| Prep Templates | `PrepTemplatesSection`: a `PrepSearch` (2+ preps), then `PrepsTable` with clickable rows (first prep selected) and that prep's `ArtifactNetwork` to the right, or below in the compact modal. A searched prep past row 20 opens the full table. |
| Prep tree | `StudyOutputs` (titled "Outputs" before 2026-10-09; its collapse id is still `study-modal-outputs`): the processing network one prep at a time, picked with `PrepSearch` (plus "Other" for unlinked artifacts), then `StudyActionBar`. |

The Per-sample FASTQ section is not rendered for now. `ArtifactNetwork` draws every artifact, including intermediate ones such as Demultiplexed, and nothing but the chart shows until a node is clicked. Archived artifacts (Qiita drops their parent links) are hidden behind a "N archived artifacts hidden · Show" note. The chart opens scaled to fit the whole graph (never above 1×); the wheel zooms at the cursor up to 2.5× and is not passed on, so the modal neither scrolls nor auto-expands under it; dragging pans. Only a study whose cached detail has no graph falls back to `ArtifactOutputsView`'s flat table; the Merge panel keeps `ArtifactOutputsView` and its selectable BIOM cards.

**Study widgets in chat replies (added 2026-10).** The chat's study tools (see [`05-agent.md`](05-agent.md#study-detail-tools-added-2026-10)) save a small `ui_payload` of ids.

- **Dispatch:** `ToolResultWidget` hands every kind in `STUDY_WIDGET_KINDS` to `ChatStudyWidget` (`chat_study_widgets.js`).
- **Data:** the widget loads what it shows through the study view's own endpoints and caches (`fetchStudyDetail`, `/sample-preps`, `/preps/<k>/samples`, `/samples/<id>`). A reloaded chat therefore re-renders its widgets.
- **Reuse:** the widgets reuse the study view's components: `PrepTemplatesSection`, `StudySamplesSection`, `PrepGroupedSamples` (with a `dataType` filter), `SampleFieldsCard`, and `ArtifactNetwork` with `zoomNeedsModifier` and `showPaths`.
- **Layout:** each sits in an error boundary under a head with **Open study ↗**. That is a real `#/studies/<id>` link: a plain click opens the page in place with `fromModal: true`, so Back returns to the chat.
- **App state:** the widgets reach it through one `widgetCtx` (`chatWidgetCtx(s)`, defined in `chat_study_widgets.js` and called on every render from `app_render.js`):
  - `agg` — the app's single `useAggregations`, so an Add from the chat updates the Sample Aggregation tab;
  - `workspaces` — the sidebar's workspace list and an `apply` that patches it from a returned project (`WorkspaceUpdateCard`);
  - `sending`;
  - `openStudyPage`;
  - `openAggregations`, and `openAggregation(id)` for one aggregation;
  - `sendCommand`, which the "Which study?" picker uses to re-send the command with the chosen id.
- **Study card:** every study display opens with `ChatStudyCard`: the Browse grid's `StudyCard`, look only (no click, no buttons). The study report (`SamplesReportBubble`) and the aggregation card use it too, and the "Which study?" picker is a grid of them with **Use** as each card's only action. It shows what the payload has at once, then the full header from `fetchStudyHeader` (`utils.js`), which caches `GET /studies/<id>` per study with in-flight de-duplication, like `fetchStudyDetail`.
- **Memo:** `ToolCallCard` is memoized, and `widgetCtx` is rebuilt every render. So `toolCardPropsEqual` compares its live parts (`agg.aggregations`, `workspaces.list` and `sending`), not the object, as well as `seg`, `msgKey` and the `pinnedStudyIds` contents.

**This chat's aggregation.** `useAggregations` holds saved aggregations and every chat's temporary one (`chat_id` set).
- **Tab and Browse picker:** both list only saved ones.
- **The bar:** `ChatAggregationBar` finds the open chat's temporary aggregation by `chat_id` + scope.
- **After a tool writes server-side:** a widget calls `agg.sync(id)` (`GET /api/aggregations/<id>`) when the live list lacks that aggregation or holds an older copy, so the bar updates at once.
- **Opening one in the tab:** `agg.focus(id)` plus the aggregations view (`chatWidgetCtx.openAggregation`). This works for a temporary one too, which the tab then shows marked "temporary · from a chat" with Save….

**`useOutsideClose`** (`hooks/useOutsideClose.js`) closes the model picker on a mousedown anywhere outside it, except on the model chip, which toggles the picker itself. The listener attaches on the next tick, because the "+" menu and the slash menu open the picker on a mousedown that is still bubbling.

### Markdown and XSS

Model output is untrusted input, and it is rendered as HTML in exactly two places — `app_render.js` for legacy plain-token messages, and `agent_timeline.js :: AgentMessageBubble` for agent text segments. Both render through `MarkdownText` (`components.js`), which memoises `renderMarkdown(content)` (`utils.js`):

```js
const raw = marked.parse(src);
let html  = DOMPurify.sanitize(raw, { ADD_ATTR: ['target'] });
// then: external links get target="_blank" rel="noopener noreferrer"; tables get a scroll wrapper
```

`marked.parse` produces HTML from the model's markdown; `DOMPurify.sanitize` strips scripts, event handlers, and dangerous URLs from it. **The sanitize step is the mitigation, and it must never be dropped from either call site.** If DOMPurify is missing — its CDN file failed the SRI check or didn't load — `utils.js :: renderMarkdown` shows the text HTML-escaped rather than unsanitized. This matters more here than in a typical application because the CSRF token lives in a JavaScript variable, so successful script injection in the page defeats it — the dependency is noted from the other direction in [`02-authentication.md`](02-authentication.md). Everything else the model influences (tool labels, result summaries, SQL text) is rendered as text nodes, not HTML.

---



## Styling and theming

`frontend/style.css` is 1,980 lines and the largest source file in the repository. There is no preprocessor, no CSS-in-JS, and no utility framework — one stylesheet, plain CSS, organised by feature with comment banners.

**Tokens.** A `:root` block defines custom properties for surfaces (`--bg`, `--surface`, `--sidebar-bg`, `--border`, `--border-soft`), text (`--text`, `--text-2`, `--text-3`), accent (`--accent`, `--accent-h`, `--accent-soft`), radii, and layout constants (`--sidebar-w: 280px`, `--chat-max-w: 860px`, `--t: 140ms ease`). A second group defines aliases — `--text-1`, `--surface-2`, `--accent-2`, `--bg-2`, `--bg-3` — pointing at the primary tokens, because the merge and artifact-tree rules were written against a different naming scheme and the aliases were cheaper than renaming every rule.

**The palette** is warm off-white and terracotta rather than the usual blue-grey: a `#FAF9F7` page, `#F2F0EC` sidebar, `#FFFFFF` surfaces, `#1A1A18` text, and a `#C2522D` accent. Dark mode inverts to near-black warm greys (`#171614` page, `#1F1E1B` surfaces) with a lifted `#E0714A` accent.

**Dark mode is class-based, not a media query.** The switch is a single block:

```css
.app.dark { --bg: #171614; --surface: #1F1E1B; /* … */ }
```

`renderApp` writes `className={`app${theme === 'dark' ? ' dark' : ''}`}` on the root element, and every rule underneath reads tokens, so the whole application re-themes from that one class. Using `@media (prefers-color-scheme: dark)` instead would mean the OS setting is authoritative and the in-app toggle could not override it — which is the wrong behaviour here, because the light palette is tuned for reading dense study metadata under bright lab lighting regardless of what the laptop's system theme says. The class approach makes the user's explicit choice win, and persists it to `localStorage['ui:theme']`.

Only two `@media` blocks exist at all, both narrow-viewport layout adjustments in `style.css`. A handful of `.dark`-prefixed overrides handle cases where a token swap is not enough (the user's message bubble, merge validation colors, the sign-in error, the processing chart's job green).

### `localStorage` keys

Seven keys, all UI preference or input history, none of them security-relevant:


| Key                      | Written by                                      | Holds                                  |
| ------------------------ | ----------------------------------------------- | -------------------------------------- |
| `ui:theme`               | `app_state.js :: setTheme`                      | `'light'` or `'dark'`                  |
| `llm:model`              | `hooks/useModelSelection.js`                    | Global default model id                |
| `model:chat:<chatId>`    | `hooks/useModelSelection.js`                    | Per-chat model override                |
| `collapse:<sectionId>`   | `components.js :: CollapsibleSection`           | `'1'` / `'0'` open state               |
| `qiita_tree_view`        | `merge_tree.js :: useTreeView`                  | `'tree'` or the indented-list view     |
| `qe-history:<name>`      | `hooks/useInputHistory.js :: record`            | The last 50 entries sent from that box |
| `qe-results-panel-width` | `search_results_panel.js :: SearchResultsPanel` | The search-results drawer's width (px) |


Every read and write except `merge_tree.js :: useTreeView`'s is wrapped in `try/catch`, so private-browsing modes that throw on `localStorage` access degrade to defaults rather than breaking the page; the provenance tree is the one exception. `useModelSelection` also validates the stored id against the known model list before using it, so a model removed from `config.py` does not strand a chat pointing at something the backend will reject.

---

## Project chat vs. global chat

Both scopes use the agentic segment renderer. The difference is authorization and tools:

- **Global chat** passes `TOOL_SCHEMAS` — public `search_studies` (with deep sample search: the global composer sends `deep_search: true`), `get_study_report`, `pin_study` and `search_by_sample`.
- **Project chat** passes `PROJECT_TOOL_SCHEMAS` — `search_project_studies` (SQLite membership only), `get_project_study_report`, and `pin_study`. The model cannot call public search tools even if it tries.
- **Both** lists end with the same 13 study tools (`helpers/agent_tool_schemas.py :: STUDY_TOOL_SCHEMAS`): preps, samples, sample metadata, prep graph, artifact files, aggregations, workspaces, `export_table` and `resolve_study`.

Compare the two `streamChat` call sites in `frontend/js/app_state.js :: sendMessage`. Both branches pass `onTokenAgent`, `onAgentStart`, `onSegmentToolCall`, `onSegmentToolResult`, and `onDone`; both `onDone` handlers apply `payload.title` to their chat's cache entry via `applyStreamDone` and, when present, patch the matching sidebar row (`openProject.chats` for project, `globalChats` for global) from the same value.

The full protocol — SSE event types, segment construction, and `ui_payload` persistence — is in [`06-streaming-and-chat.md`](06-streaming-and-chat.md).

---



## Known limitations

Stated plainly.

- **There are no frontend tests of any kind.** No unit tests, no component tests, no end-to-end browser tests, no test runner, no `package.json` to hang one off. The backend has a `tests/` tree with unit, e2e, and benchmark suites; the frontend has nothing. Every frontend change is verified by a human opening a browser, which is why `CLAUDE.md` requires running barnacle and walking the golden path before calling a UI change done. This is the single largest gap in the frontend's engineering story.
- ~~No URL routing.~~ Fixed — see "URL routing" above. Chats and studies are both hash-addressable; chat links remain owner-only (existing session/ownership checks are unchanged), studies are global-scoped and gated only by `is_study_public`.
- **Four files exceed the repo's 750-line cap** (500 until 2026-10-01) — `style.css` (1980, exempt in practice as a stylesheet), `app_state.js` (1052, TKT-036), `components.js` (813, TKT-038), and `app_render.js` (862, TKT-037). All three JS splits are planned and unstarted.
- **Runtime transpile cost on every cold load.** About 8,400 lines through Babel standalone before first paint, with no minification and no caching of the compiled output. TKT-020.
- **Manual cache-bust versioning.** A forgotten `?v=` bump ships a fix that the developer sees and users do not.
- ~~`SamplesReportBubble` calls hooks after an early return.~~ Fixed — `frontend/js/components.js :: SamplesReportBubble` no longer returns early, so its hooks always run in the same order.
- ~~A cancelled stream leaves a permanent spinner.~~ Fixed — Stop's `AbortError` path runs `_finalizeStreamedMessage`, and the server saves the partial turn; see [`06-streaming-and-chat.md`](06-streaming-and-chat.md#cancellation). The `sending` guard also means a new message can't cancel a running stream.
- **Segment tool results are matched by name.** `onSegmentToolResult` marks *every* not-yet-done segment with a matching `name`. That is safe because each name carries the full provider call id (`backend/helpers/agent.py :: _execute_tool_call`, `tool_{name}_{call_id}`), so two calls to the same tool never share one (`tests/agent/test_tool_call_ids.py`).
- ~~Failed pins diverge silently.~~ Fixed — `mutatePin` rolls a failed pin or unpin back and shows the error (see "The no-refresh pattern" above).
- **No-refresh gaps.** A few sidebar mutations leave a list stale until a reload (TKT-110); see "Where the rule doesn't hold yet" above.

---

*See also:* [`06-streaming-and-chat.md`](06-streaming-and-chat.md) *for the SSE protocol and segment model this chapter defers to ·* [`02-authentication.md`](02-authentication.md) *for the server side of the auth state machine ·* [`appendix-a-api-reference.md`](appendix-a-api-reference.md) *for every endpoint the frontend calls ·* [`11-roadmap.md`](11-roadmap.md) *for TKT-012, TKT-020, and the file-split tickets.*