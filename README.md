# QiitaExplore

**A local-first research console for the Qiita microbiome database — search, curate, and chat with an LLM agent that's grounded in real study data.**

[![Build Status](https://img.shields.io/badge/build-passing-brightgreen)](#) [![License: BSD-3-Clause](https://img.shields.io/badge/license-BSD--3--Clause-blue)](LICENSE) [![Version](https://img.shields.io/badge/version-0.1.0-informational)](#) [![Python](https://img.shields.io/badge/python-3.9-blue)](#quick-start--installation)

---

## The Problem & The Solution

[Qiita](https://qiita.ucsd.edu/) hosts thousands of public microbiome studies, but the only way to work with them today is manual: click through the web UI one study at a time, download BIOM artifacts by hand, and cross-reference sample metadata in a spreadsheet before you can even tell whether a study is relevant to your question. There's no way to ask "which studies have stool samples from mice on a high-fat diet" and get an answer grounded in the actual per-sample metadata — and combining artifacts from multiple studies into one analysis-ready BIOM table means writing one-off scripts every time.

QiitaExplore replaces that manual loop with a local web console that sits in front of the read-only Qiita Postgres database. It gives you full-text *and* sample-metadata search in one query, lets you collect studies into projects and chat with an LLM agent that can call real search/report tools against the database instead of hallucinating, and ships a guided workspace for validating and merging BIOM artifacts across studies — all without needing to stand up a build pipeline or touch the production Qiita database.

## Key Features

- **Agentic study chat** — Tool-calling LLM loop (`search_studies`, `get_study_report`, `pin_study`, `search_by_sample`, plus 13 tools for study detail, aggregations, workspaces and exports) streams results over SSE as the model works, so you see each tool call and its result rendered inline instead of waiting on a single opaque response.
- **Combined text + sample-metadata search** — Queries expand keyword variants (`mouse` ↔ `mice`, `bacterium` ↔ `bacteria`), auto-detect data types (`shotgun`/`WGS` → `Metagenomic`), and fan out bounded, per-study EXISTS probes across each study's `sample_{id}` JSONB column — so metadata search never triggers a full-table scan.
- **Project-based curation** — Group studies into projects, hold a running chat scoped to each project's context, and pin individual studies into any chat. Adding a study, starting a chat and pinning update the UI from the response body directly — no page refresh, no re-fetch.
- **BIOM merge workspace** — Select studies and samples across a merge workspace, validate compatibility, and run a merge job that produces a single combined BIOM artifact you can download.
- **Bounded, cached data access** — Study detail (preps, artifacts, sample counts) is fetched lazily on first view and cached for 6 hours, so the read-only Qiita database only ever sees the queries you actually need.

## 📸 Screenshots & Demo
### Home Page
![](assets/dashboard.png)

### Discovery Agent View
![Agentic chat panel with a tool-call card expanded to show search_studies arguments and results](assets/agent-chat.png)

### BIOM Merges View
![BIOM merge workspace showing selected studies, sample counts, and validation status](assets/merge-workspace.png)

## Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Backend API | Flask + Gunicorn (`gthread` workers) | Thin, synchronous REST + SSE streaming layer over a read-only data source; Gunicorn's threaded workers handle concurrent streaming chats without an async rewrite. |
| Frontend | React via Babel standalone (no build step) | Zero-install iteration for a local research tool — clone, open `index.html`, done. No webpack/Vite pipeline to maintain. |
| Local store | SQLite | Projects, chats, and cache tables live entirely on disk next to the app — no separate database service to run for local state. |
| Source of truth | PostgreSQL (Qiita production schema, read-only) | Studies, preps, and per-study sample metadata are queried directly over pooled psycopg2 connections (`qiita_explore/backend/helpers/pg_pool.py`), configured through the vendored, trimmed Qiita config layer (`qiita_core`) — never written to. |
| LLM | OpenAI-compatible client → NRP-Nautilus endpoint; Anthropic SDK for Claude | Swappable model roster (`minimax-m2` by default, `qwen3-small`, `deepseek-v4-flash`, `glm-5`, and three Claude models) behind one `get_client` interface; every model gets the same tools through one agent loop (`stream_agent`). |
| Data processing | `biom-format` (with its `numpy` and `h5py`) | Standard microbiome tooling for reading BIOM artifacts and writing merge results. |

## Quick Start / Installation

### Prerequisites

- Python 3.9+ (pinned for the `numpy` version used here)
- Access to a Qiita PostgreSQL database (read-only credentials are sufficient)
- A Qiita config file with `[main]`, `[redis]`, `[postgres]`, `[smtp]`, `[ebi]` and `[portal]` sections — the vendored `qiita_core` refuses a file missing any of them
- A `[redis]` section in that config file (the vendored `qiita_core` config layer requires it; nothing in QiitaExplore connects to Redis)
- An NRP-Nautilus API key for the LLM endpoint

### Clone

```bash
git clone https://github.com/<your-org>/qiita-explore.git
cd qiita-explore
```

### Install dependencies

```bash
conda create -n qiita-web python=3.9
conda activate qiita-web   # start_barnacle.sh activates this name
pip install -r qiita_explore/requirements.txt
```

### Configure environment

Copy the example below into a `.env` file (or export the variables directly):

```bash
# .env.example

# Path to your Qiita config file (postgres credentials). start_barnacle.sh
# exports its own hardcoded path, so edit the script on another host.
QIITA_CONFIG_FP=/path/to/your/qiita_config.cfg

# NRP-Nautilus LLM API key (either name is accepted)
OPENAI_API_KEY=your-nrp-nautilus-key

# Optional: override the local SQLite store location
QIITA_EXPERIMENT_DB_PATH=/path/to/projects.db

# Login. The default methods are classic,miint; with qiita-miint login on, the
# backend refuses to start until QIITA_CONTROL_PLANE_URL is set (or set
# QIITA_EXPLORE_LOGIN_METHODS=classic). Sign-in answers 503 until the public
# origin is set. Full list: docs/appendix-d-configuration.md
QIITA_CONTROL_PLANE_URL=https://your-qiita-miint-host
QIITA_EXPLORE_PUBLIC_ORIGIN=https://your-public-origin
```

### Run the app

```bash
# Development (Flask dev server, http://localhost:5001)
python qiita_explore/backend/run.py

# Production-style (Gunicorn, 4 workers, 2 threads each)
bash qiita_explore/start_barnacle.sh
```

The frontend needs no build step — React is transpiled at runtime via Babel standalone. Flask serves only the API: serve `qiita_explore/frontend/` with a web server that also proxies `/api` to the backend (production uses Caddy on kl-remote — see [`DEPLOYING.md`](DEPLOYING.md)), or locally with any static server plus an `api-base` override pointing at the backend (see the note in `qiita_explore/frontend/index.html`).

## Architecture / How It Works

```mermaid
flowchart LR
    subgraph Browser
        UI[React UI<br/>Babel standalone]
    end

    subgraph Backend["Flask + Gunicorn API"]
        Routes[REST + SSE routes]
        Agent[Agentic tool loop]
        Cache[study_detail_cache<br/>6h TTL]
    end

    Local[(SQLite<br/>projects, chats, cache)]
    Qiita[(PostgreSQL<br/>Qiita DB — read only)]
    LLM[NRP-Nautilus<br/>OpenAI-compatible LLM]

    UI -- "fetch / stream" --> Routes
    Routes --> Agent
    Agent -- "17 tools: search_studies, get_study_report,<br/>pin_study, search_by_sample, study tools" --> Qiita
    Agent -- "streamed tokens + tool events" --> LLM
    Routes --> Local
    Routes --> Cache
    Cache -.-> Qiita
```

```
qiita_explore/
  backend/
    routes/       REST + SSE endpoints (studies, projects, chats, merges)
    helpers/      Agent loop, tool definitions, search, BIOM merge logic
    store/        SQLite access (projects, chats, merge workspaces, cache)
  frontend/
    js/           React components, state, and rendering (no bundler)
qiita_db/         Vendored, trimmed Qiita DB connection layer (read-only)
qiita_core/       Vendored, trimmed Qiita config/exceptions
```

A study's detail (preps, artifacts, samples) goes through `study_detail_cache` before hitting Postgres, while search and browse query Postgres directly; a chat message enters the agentic tool loop, which streams its tool calls, their results and the model's answer back to the browser over SSE as they're produced.

## Contributing & License

Issues and pull requests are welcome — if you're proposing a non-trivial change, please open an issue first so we can talk through the approach. Unplanned or exploratory work is tracked in [`TICKETS/tickets.md`](TICKETS/tickets.md) rather than shipped as speculative code.

This project is licensed under the **BSD 3-Clause License** (inherited from the upstream Qiita project) — see [LICENSE](LICENSE) for the full text.
