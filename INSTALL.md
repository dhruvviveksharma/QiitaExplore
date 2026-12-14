# Installation

## Prerequisites

- Python 3.9+ (3.9 recommended for the numpy pin)
- Access to the Qiita PostgreSQL database (read-only)
- A Qiita config file (sets DB credentials — see below)
- A `[redis]` section in that config file (the vendored `qiita_core` config layer requires it; nothing in QiitaExplore connects to Redis)
- An NRP-Nautilus API key for the LLM endpoint

## Python setup

```bash
# Create and activate a virtual environment (or conda env)
conda create -n qiita-web python=3.9
conda activate qiita-web

# Install all dependencies
pip install -r qiita_explore/requirements.txt
```

## Frontend setup

No build step required. The frontend uses React via Babel standalone loaded from CDN. Serve the `qiita_explore/frontend/` directory with any static web server; Flask serves only the API. Locally, point the page at the backend with an `api-base` meta tag (see the note in `qiita_explore/frontend/index.html`); in production Caddy serves the files and proxies `/api` (see [`DEPLOYING.md`](DEPLOYING.md)).

## Configuration

### 1. Qiita config file

Set the `QIITA_CONFIG_FP` environment variable to point at your Qiita config file, with `[main]`, `[redis]`, `[postgres]`, `[smtp]`, `[ebi]` and `[portal]` sections — the vendored `qiita_core` refuses a file missing any of them. If unset, it silently falls back to `qiita_core/support_files/config_test.cfg` (TKT-113). `start_barnacle.sh` exports its own hardcoded path, overriding yours, so edit the script on another host.

```bash
export QIITA_CONFIG_FP="/path/to/your/qiita_config.cfg"
```

### 2. LLM API key

```bash
export OPENAI_API_KEY="your-nrp-nautilus-key"
# or
export API_KEY="your-nrp-nautilus-key"
```

### 3. (Optional) SQLite database path

By default the local SQLite store lives at `qiita_explore/backend/data/projects.db` (`start_barnacle.sh` instead uses `$QE_DATA_ROOT/projects.db` from `detect_env.sh`). Override with:

```bash
export QIITA_EXPERIMENT_DB_PATH="/path/to/projects.db"
```

### 4. Login

The default login methods are `classic,miint`. With qiita-miint login on, the backend refuses to start until `QIITA_CONTROL_PLANE_URL` is set (or set `QIITA_EXPLORE_LOGIN_METHODS=classic`). Sign-in answers 503 until `QIITA_EXPLORE_PUBLIC_ORIGIN` (or `QIITA_EXPLORE_ALLOWED_ORIGINS`) is set. The full list is in [`docs/appendix-d-configuration.md`](docs/appendix-d-configuration.md).

```bash
export QIITA_CONTROL_PLANE_URL="https://your-qiita-miint-host"
export QIITA_EXPLORE_PUBLIC_ORIGIN="https://your-public-origin"
```

## Running (development)

```bash
python qiita_explore/backend/run.py
# Starts Flask on http://localhost:5001
```

## Running (production / barnacle)

```bash
bash qiita_explore/start_barnacle.sh
# Starts gunicorn on port 5001 on master, 5002 on any other branch (detect_env.sh), 4 workers, 2 threads each
```

For nginx proxying, update the `root` path in `qiita_explore/nginx.conf` to your absolute path to `qiita_explore/frontend/`.

## Port conventions

| Context | Port |
|---------|------|
| master / production / barnacle | 5001 |
| Any other branch (dev/testing) | 5002 |
