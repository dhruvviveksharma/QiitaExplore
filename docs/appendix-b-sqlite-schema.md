# Appendix B — Local SQLite Schema

Complete reference for QiitaExplore's local SQLite store: the 22 tables, 15 named indexes and 10 declared foreign keys (counted from `store/db.py`, 2026-12-14), their owning modules, and the migration behavior that runs on every import. The login limiter keeps three more tables in a separate file — see [The login limiter file](#the-login-limiter-file).

---

## Conventions

### Database location

The path comes from the `QIITA_EXPERIMENT_DB_PATH` environment variable, defaulting to `backend/data/projects.db`:

```python
_DEFAULT_DATA_DIR = os.path.join(os.path.dirname(os.path.dirname(__file__)), "data")
os.makedirs(_DEFAULT_DATA_DIR, exist_ok=True)
DB_PATH = os.getenv("QIITA_EXPERIMENT_DB_PATH", os.path.join(_DEFAULT_DATA_DIR, "projects.db"))
```

The data directory is created at import time if absent (`backend/store/db.py`, module level).

### Connection PRAGMAs

Every connection is opened fresh by `backend/store/db.py :: _conn`, with `sqlite3.connect(DB_PATH, timeout=30.0)`, and configured identically:

| PRAGMA | Value | Why |
|---|---|---|
| `busy_timeout` | `30000` | Wait up to 30 s for a lock held by another worker instead of failing with "database is locked" (the connect `timeout` sets the same 30 s). |
| `foreign_keys` | `ON` | SQLite defaults FK enforcement to *off* per connection. Without this, the `ON DELETE CASCADE` clauses in the DDL would be inert. |
| `journal_mode` | `WAL`, or `DELETE` when `DB_PATH` starts with `/ddn_scratch/` | Write-ahead logging lets readers proceed during writes, which matters because Gunicorn runs 4 worker processes against the same file. But WAL needs reliable POSIX locking and shared memory, which the `/ddn_scratch` network filesystem doesn't give under multi-worker contention, so a database there uses SQLite's rollback journal instead (`_JOURNAL_MODE`). |
| `synchronous` | `NORMAL` | Trades a small durability window at OS-crash time for write throughput. Safe under WAL. |

`row_factory` is set to `sqlite3.Row`, and `backend/store/db.py :: _as_dict` converts rows to plain dicts (returning `None` for a `None` row) so callers never leak `sqlite3.Row` objects into JSON serialization. There is no connection pool — each store function opens a connection and works inside a `with` block. The `with` commits or rolls back; it does not close the connection, which is closed only when Python frees the object. The users migration's own connection is the one closed explicitly.

### Timestamps

All timestamp columns are `TEXT`, written by `backend/store/db.py :: _now` as `datetime.utcnow().isoformat() + "Z"`. They sort lexicographically, which is what every `ORDER BY ... DESC` in the CRUD layer relies on. Nothing in the store uses SQLite's native date functions.

### Ownership columns and the `"default"` fallback

Eight tables carry a `user_id TEXT NOT NULL` column: `projects`, `project_chats`, `global_chats`, `merge_workspaces`, `merge_jobs`, `aggregations`, `chat_exports`, and `auth_sessions`. For all but `auth_sessions`, `user_id` is the tenancy key — every read and write in the CRUD layer filters on it, and there is no cross-user fallback (see the docstring on `backend/store/crud.py :: get_project`).

Values come from one of two places:

- **Authenticated requests** — `g.user_id`, set by `backend/helpers/auth_middleware.py` from the session cookie, matching `users.user_id`: an opaque `q` + 16-hex id for accounts created since 2026-10 (by either login), or the old `str(principal_idx)` for accounts from the qiita-miint-only era.
- **Unauthenticated / legacy rows** — the literal string `"default"`, produced by `backend/store/db.py :: _resolve_user`:

  ```python
  def _resolve_user(user_id):
      return (user_id or "").strip() or "default"
  ```

  Empty string, whitespace, and `None` all collapse to `"default"`. This is the pre-authentication tenancy fallback: every row created before the auth system existed is owned by `"default"`. The one-time claim that could reassign those rows (`backend/store/legacy_claim.py`) was removed on 2026-10-12, so they stay owned by no one who can log in.

**None of the `user_id` columns declare a foreign key to `users`.** That is deliberate and load-bearing: `"default"` has no `users` row, so an FK would reject every legacy row. The relationship is application-enforced only.

`backend/store/crud.py`, `global_chat_crud.py`, `chat_turn_persist.py` and `chat_move.py` call `_resolve_user()` wherever they filter on `user_id` (`cache.py` doesn't; its tables have no `user_id`). `backend/store/merge_crud.py`, `aggregation_crud.py` and `export_crud.py` do **not** — they store whatever `g.user_id` holds verbatim. In practice the auth middleware guarantees a non-empty value, so the two paths agree, but the merge, aggregation and export tables have no `"default"` normalization of their own.

### Migration philosophy

Forward-only and additive. There is no schema version number and no down-migration path. New tables arrive as `CREATE TABLE IF NOT EXISTS` inside the single `executescript` in `backend/store/db.py :: _create_schema`; new columns arrive as bare `ALTER TABLE ... ADD COLUMN` wrapped in `try: / except Exception: pass`, so re-running against an already-migrated database is a no-op.

The `meta` table is not a schema-version table — nothing reads a version from it before deciding what to migrate; the one key a migration consults is `workspace_public_preps_v1`, a once-only guard. The one case this model cannot handle is a table whose *shape* changed: `CREATE TABLE IF NOT EXISTS` sees the name exists and does nothing. `users` has needed that twice, and has a hand-written escape hatch for each: `_reconcile_legacy_users_table` (the pre-authentication shape) and `_migrate_users_to_email_v1` (the qiita-miint and classic_v1 shapes, 2026-10).

### Import-time bootstrap

The last line of `backend/store/db.py` is a bare call:

```python
_bootstrap()
```

Importing anything from `store` — including `from store import get_project` via the facade — opens the database, creates missing tables and indexes, runs every additive `ALTER`, and runs the one-time migrations once each. There is no explicit `init_db()` to call and no way to import the module without this side effect.

Consequences worth knowing:

- Under Gunicorn with 4 workers, `_bootstrap()` runs up to 4 times. Every statement is idempotent, so concurrent bootstraps converge, but they contend for the write lock at startup.
- Tests that want an isolated database must set `QIITA_EXPERIMENT_DB_PATH` **before** the first `import store` anywhere in the process.
- A malformed or unwritable database path surfaces as an exception at import, not at first query.

### The public facade

`backend/store/__init__.py` re-exports a flat function surface from `crud`, `global_chat_crud`, `chat_move`, `chat_turn_persist` (the two history loaders only), `merge_crud`, `aggregation_crud`, `export_crud`, and `cache`, so callers write `from store import get_project, upsert_study_detail_cache, ...`. Absent from the facade: `auth_store`, `get_setting` in `crud.py`, and the turn writers in `chat_turn_persist` — imported by fully qualified path (`from store.auth_store import create_session`, `from store.chat_turn_persist import append_user_message`), which keeps the auth surface visibly separate from the general data surface. A few helpers (`sample_files.py`, `biom_samples.py`) also import `store.cache` directly.

---

## ER diagram

**Legend**

- **Solid line (`--`)** — a foreign key *declared in the DDL* and enforced by SQLite (`PRAGMA foreign_keys = ON` is set on every connection).
- **Dashed line (`..`)** — a relationship enforced only by application code. SQLite does not know about it, and orphan rows are possible.

There are **10 declared foreign keys** and several conventional relationships.

```mermaid
erDiagram
    users ||--o{ auth_sessions : "FK CASCADE"
    users ||..o{ projects : "user_id (no FK)"
    users ||..o{ project_chats : "user_id (no FK)"
    users ||..o{ global_chats : "user_id (no FK)"
    users ||..o{ merge_workspaces : "user_id (no FK)"
    users ||..o{ merge_jobs : "user_id (no FK)"
    users ||..o{ aggregations : "user_id (no FK)"
    users ||..o{ chat_exports : "user_id (no FK)"

    projects ||--o{ project_studies : "FK CASCADE"
    projects ||--o{ project_chats : "FK CASCADE"
    project_chats ||--o{ project_chat_messages : "FK CASCADE"

    global_chats ||--o{ global_chat_messages : "FK CASCADE"

    merge_workspaces ||--o{ merge_workspace_studies : "FK CASCADE"
    merge_workspaces ||--o{ merge_jobs : "FK SET NULL"

    aggregations ||--o{ aggregation_studies : "FK CASCADE"
    aggregation_studies ||--o{ aggregation_files : "composite FK CASCADE"
    aggregation_studies ||--o{ aggregation_samples : "legacy, composite FK CASCADE"

    project_chats }o..o{ chat_pinned_studies : "chat_scope='project' (no FK)"
    global_chats }o..o{ chat_pinned_studies : "chat_scope='global' (no FK)"

    project_studies }o..o| study_detail_cache : "study_id (no FK)"
    merge_workspace_studies }o..o| study_detail_cache : "study_id (no FK)"
    merge_workspace_studies }o..o{ biom_sample_cache : "artifact_id (no FK)"
    aggregation_studies }o..o| study_sample_files_cache : "study_id (no FK)"

    meta {
        TEXT key PK
        TEXT value
    }
```

`meta` is drawn standalone — it is a key/value side table with no relationships at all.

**Why `chat_pinned_studies` has no foreign key.** Its `chat_id` is polymorphic: the same column points at `project_chats.chat_id` when `chat_scope = 'project'` and at `global_chats.chat_id` when `chat_scope = 'global'`. SQLite has no conditional or polymorphic foreign keys, so declaring one is not possible without splitting the table in two. The cost is real: deleting a chat cascades its messages but leaves its pin rows behind as orphans (see the table section below).

`study_detail_cache.study_id`, `study_sample_files_cache.study_id`, `study_human_reads_cache.study_id` and `biom_sample_cache.artifact_id` reference entities that live in the **Qiita PostgreSQL database**, not in this file. No FK is possible by construction.

---

## Tables

### table-meta

Key/value side table. Holds one-off migration markers and, on older databases, the Anthropic key written by the former `POST /api/settings`.

| Name | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `key` | TEXT | no (PK) | — | Setting name. |
| `value` | TEXT | yes | — | Setting value, always stored as text. |

**Keys/constraints:** `key` is the primary key.

**Known keys:**

| Key | Written by | Meaning |
|---|---|---|
| `tinydb_imported` | *(nothing)* | Left by the removed one-time TinyDB import, on databases where it ran. Never read. |
| `users_email_v1` | `backend/store/db.py :: _migrate_users_to_email_v1` | Timestamp of the one-time `users` rebuild into the one-account-per-email shape. Informational: the migration decides it is done from the `users` shape (both `email` and `user_level` columns), not from this key. Absent on a database that was created in the current shape. |
| `workspace_public_preps_v1` | `backend/store/db.py :: _clear_workspace_preps_v1` | Timestamp of the one-time clear of `project_studies.preps_json` (TKT-105). Unlike `users_email_v1`, this key is the guard: the clear runs only on the boot whose `INSERT OR IGNORE` of the key lands. |
| `users_classic_v1` | *(nothing, since 2026-10)* | Left by this branch's earlier classic-only migration, on databases where it ran. Never read. |
| `default_claimed_by`, `default_claimed_at` | *(nothing, since 2026-10-12)* | Left by the removed legacy claim, on databases where it ran. Never read. |
| `anthropic_api_key` | *(nothing, since 2026-10-12)* | The shared Anthropic key, **in plaintext**, written by the removed `POST /api/settings`. Still read: `config.py :: get_client` and `GET /api/settings` prefer it over `ANTHROPIC_API_KEY`. Delete the row to fall back to the env var. |

**Writes owned by:** `backend/store/db.py :: _migrate_users_to_email_v1` and `_clear_workspace_preps_v1`. Rows are never evicted. (`crud.py :: set_setting` was removed with `POST /api/settings`; the TinyDB import that wrote `tinydb_imported` is no longer in `db.py` either.)

---

### table-projects

A user-owned collection of Qiita studies plus its chats. The root of the project ownership tree.

| Name | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `project_id` | TEXT | no (PK) | — | 8-char UUID prefix (`str(uuid.uuid4())[:8]`). |
| `user_id` | TEXT | no | — | Owner. `"default"` for pre-auth rows. |
| `name` | TEXT | no | — | Display name; falls back to `"Untitled"` when blank. |
| `created_at` | TEXT | yes | — | ISO-8601 UTC with `Z` suffix. |
| `updated_at` | TEXT | yes | — | Bumped on nearly every child mutation, not only on rename. |

**Keys/constraints:** PK on `project_id`. `user_id` is *not* an FK (see Conventions). Two child tables reference it with `ON DELETE CASCADE`.

**Writes owned by:** `backend/store/crud.py` — `create_project`, `update_project`, `delete_project`, and `updated_at` bumps inside `add_study_to_project`, `remove_study_from_project`, `create_chat`, `append_chat_messages`, `delete_chat`; also `backend/store/chat_turn_persist.py :: append_user_message` (an agent turn).

**Lifecycle:** deletion is owner-scoped (`WHERE project_id = ? AND user_id = ?`) and cascades to `project_studies`, `project_chats`, and `project_chat_messages` (transitively). `updated_at` doubles as the sidebar sort key — hence the child-mutation bumps.

---

### table-project_studies

Denormalized copy of the Qiita study metadata a project has collected. Deliberately a snapshot, not a live view — it lets the sidebar and LLM context render without touching PostgreSQL.

| Name | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `project_id` | TEXT | no (PK part) | — | Owning project. |
| `study_id` | INTEGER | no (PK part) | — | Qiita study ID (external key into PostgreSQL). |
| `study_title` | TEXT | yes | — | Study title at time of add. |
| `study_abstract` | TEXT | yes | — | Study abstract at time of add. |
| `pi_name` | TEXT | yes | — | Principal investigator name. |
| `pi_email` | TEXT | yes | — | Principal investigator email. |
| `pi_affiliation` | TEXT | yes | — | Principal investigator affiliation. |
| `lab_person_name` | TEXT | yes | — | Lab contact name. |
| `summary_text` | TEXT | yes | — | Per-study summary. Written only at insert, from the study object the request carries; nothing updates it. |
| `added_at` | TEXT | yes | — | When the study joined the project; the list sort key. |
| `updated_at` | TEXT | yes | — | Last enrichment write. |
| `data_types` | TEXT | yes | — | *(migration)* Data types, stored as text. |
| `num_samples` | INTEGER | yes | — | *(migration)* Sample count. |
| `num_preps` | INTEGER | yes | — | *(migration)* Prep-template count. |
| `preps_json` | TEXT | yes | — | *(migration)* JSON array of prep summaries. |

**Keys/constraints:** composite PK `(project_id, study_id)` — a study can appear once per project. FK `project_id → projects(project_id) ON DELETE CASCADE`.

**Writes owned by:** `backend/store/crud.py :: add_study_to_project` (uses `INSERT OR IGNORE`, so re-adding an existing study is a silent no-op and does **not** refresh metadata) and `remove_study_from_project`. Enrichment columns are written by `backend/store/cache.py :: update_project_study_data`, called from `backend/helpers/workspace_studies.py`; `_clear_workspace_preps_v1` nulled `preps_json` once (see [Migration history](#migration-history)).

**Lifecycle:** rows live until the study is removed or the project is deleted. There is no TTL — the snapshot goes stale silently if the underlying Qiita study changes. Removing a study also deletes its pins in the project's chats (the `chat_pinned_studies` rows with `chat_scope = 'project'` whose chat belongs to the project), and project-scope pin reads join current membership, so a pin never outlives the study's place in the project.

---

### table-project_chats

A conversation thread scoped to one project.

| Name | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `chat_id` | TEXT | no (PK) | — | 8-char UUID prefix. |
| `project_id` | TEXT | no | — | Owning project. |
| `user_id` | TEXT | no | — | Owner, duplicated from the project for direct filtering. |
| `title` | TEXT | yes | — | `"New chat"` until the first message; then the first 60 chars of that message immediately; then replaced by an LLM-generated title (`helpers/chat_title.py`) once the first turn finishes. |
| `created_at` | TEXT | yes | — | Creation timestamp. |
| `updated_at` | TEXT | yes | — | Last message append; the sidebar's sort key after the pin flags. |
| `is_pinned` | INTEGER | yes | `0` | *(migration)* 1 = pinned to the top of the sidebar list. |
| `pinned_at` | TEXT | yes | — | *(migration)* When it was pinned; NULL when unpinned. |
| `is_archived` | INTEGER | yes | `0` | *(migration)* 1 = archived: hidden from the default list, shown under "Show archived". |
| `archived_at` | TEXT | yes | — | *(migration)* When it was archived; NULL when not. |
| `compaction_summary` / `compacted_through_id` | TEXT / INTEGER | yes | — | History compaction: the rolling summary of earlier turns, and the message row id it covers through (`helpers/chat_history.py`). |
| `context_usage` | TEXT | yes | — | JSON: the last agent request's size by part, for the composer's context bar (`helpers/context_usage.py`; written by `chat_turn_persist.persist_context_usage`). NULL until the chat's first agent turn. |

**Keys/constraints:** PK on `chat_id`. FK `project_id → projects(project_id) ON DELETE CASCADE`. `user_id` is redundant with `projects.user_id` but is stored so chat queries filter on both without a join — the CRUD layer consistently uses `WHERE project_id = ? AND user_id = ?`.

**Writes owned by:** `backend/store/crud.py` — `create_chat`, `append_chat_messages` (provisional title + `updated_at`), `update_chat_title`, `set_chat_pinned`, `set_chat_archived`, `delete_chat`; `backend/store/chat_move.py` (moving a chat between a project and global, or to another project); `backend/store/chat_turn_persist.py` — `append_user_message` (provisional title, atomic conditional write), `append_assistant_message` (`updated_at`), `persist_compaction_state`, `persist_context_usage`, and `set_auto_title` (the LLM title, driven from `helpers/chat_title.py` via `helpers/chat_turn.py`). Cascades to `project_chat_messages` on delete; does **not** cascade to `chat_pinned_studies`, which is left orphaned. Both auto-title writers use a `CASE`/`IN` guard against the current row rather than a stale read, so the provisional write and the LLM write can never clobber each other regardless of which lands first; only an explicit `update_chat_title` PATCH changes the title afterwards. Renaming a chat to exactly the provisional string or to `"New chat"` is indistinguishable from the default, so a later LLM title can still land on it.

---

### table-project_chat_messages

Persisted turns of a project chat, including the rendered UI payload for agentic turns.

| Name | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `id` | INTEGER | no (PK) | autoincrement | Monotonic ordering key — all reads use `ORDER BY id ASC`, never a timestamp. |
| `chat_id` | TEXT | no | — | Owning chat. |
| `role` | TEXT | no | — | `'user'` or `'assistant'`. Not constrained by a CHECK; normalization happens in Python. |
| `content` | TEXT | no | — | Message text. |
| `created_at` | TEXT | yes | — | Write timestamp. The two rows of a `/pin` or `/report` pair share one value; an agent turn's user and assistant rows are written at different times. |
| `ui_payload` | TEXT | yes | — | *(migration)* JSON blob for structured rendering — e.g. `{"kind": "agent_segments", "segments": [...], "elapsed_s": 12}`. Assistant rows only. |
| `model_transcript` | TEXT | yes | — | *(migration)* JSON: the turn's normalized tool exchange, replayed to the model in later turns (`helpers/chat_history.py`). Assistant rows of agent turns only; NULL on older rows, whose history then replays as display text only. |

**Keys/constraints:** autoincrement PK. FK `chat_id → project_chats(chat_id) ON DELETE CASCADE`.

**Writes owned by:** `backend/store/chat_turn_persist.py` for agent turns: `append_user_message` writes the user row alone, before the model runs, and `append_assistant_message` writes the assistant row on completion, or with whatever had arrived on Stop or an error (`helpers/chat_turn.py`). A turn that fails or is stopped before any output keeps its user row alone. Only `/pin` and `/report` turns write a user/assistant **pair** in one transaction, through `backend/store/crud.py :: _insert_chat_message_pair` (called from `append_chat_messages`). `backend/store/chat_move.py` copies rows when a chat moves.

**Lifecycle:** no eviction, no cap, no pruning; history grows unbounded per chat and is removed only with the chat or project. `ui_payload` is decoded on read by `backend/store/crud.py :: _decode_ui`, which returns `None` on malformed JSON rather than raising — a corrupt payload degrades to a plain text message. Moving a chat between scopes (`chat_move.py`: global to project, or out of a project) copies its messages without `model_transcript`, and doesn't carry the chat's `compaction_summary`, `compacted_through_id` or `context_usage` to the new row, so a moved chat loses its replayable tool exchanges and starts compaction over (TKT-111).

---

### table-global_chats

A conversation thread not scoped to any project — the entry point for the agentic study-search flow.

| Name | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `chat_id` | TEXT | no (PK) | — | 8-char UUID prefix. |
| `user_id` | TEXT | no | — | Owner. |
| `title` | TEXT | yes | — | `"New chat"` until the first message; then the first 60 chars of that message immediately; then replaced by an LLM-generated title (`helpers/chat_title.py`) once the first turn finishes. |
| `created_at` | TEXT | yes | — | Creation timestamp. |
| `updated_at` | TEXT | yes | — | Last message append; the sidebar's sort key after the pin flags. |
| `is_pinned` | INTEGER | yes | `0` | *(migration)* 1 = pinned to the top of the sidebar list. |
| `pinned_at` | TEXT | yes | — | *(migration)* When it was pinned; NULL when unpinned. |
| `is_archived` | INTEGER | yes | `0` | *(migration)* 1 = archived: hidden from the default list, shown under "Show archived". |
| `archived_at` | TEXT | yes | — | *(migration)* When it was archived; NULL when not. |
| `compaction_summary` / `compacted_through_id` | TEXT / INTEGER | yes | — | History compaction: the rolling summary of earlier turns, and the message row id it covers through (`helpers/chat_history.py`). |
| `context_usage` | TEXT | yes | — | JSON: the last agent request's size by part, for the composer's context bar (`helpers/context_usage.py`; written by `chat_turn_persist.persist_context_usage`). NULL until the chat's first agent turn. |

**Keys/constraints:** PK on `chat_id`. No FK at all — global chats have no parent row in this database.

**Writes owned by:** `backend/store/global_chat_crud.py` — `create_global_chat`, `append_global_chat_messages`, `update_global_chat_title`, `set_global_chat_pinned`, `set_global_chat_archived`, `delete_global_chat`; `backend/store/chat_move.py`; and the same `backend/store/chat_turn_persist.py` writers as project chats (provisional and LLM titles, `updated_at`, compaction state, context usage). Cascades to `global_chat_messages`; leaves `chat_pinned_studies` rows orphaned, same as project chats.

---

### table-global_chat_messages

Persisted turns of a global chat. Structurally identical to `project_chat_messages`.

| Name | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `id` | INTEGER | no (PK) | autoincrement | Ordering key; reads use `ORDER BY id ASC`. |
| `chat_id` | TEXT | no | — | Owning global chat. |
| `role` | TEXT | no | — | `'user'` or `'assistant'`. |
| `content` | TEXT | no | — | Message text. |
| `created_at` | TEXT | yes | — | Write timestamp. |
| `ui_payload` | TEXT | yes | — | *(migration)* JSON blob. This is where agentic tool-call segments are frozen for rehydration after a page reload. |
| `model_transcript` | TEXT | yes | — | *(migration)* JSON: the turn's normalized tool exchange, for model replay. As in `project_chat_messages`. |

**Keys/constraints:** autoincrement PK. FK `chat_id → global_chats(chat_id) ON DELETE CASCADE`.

**Writes owned by:** the same split as `project_chat_messages`: `backend/store/chat_turn_persist.py` (`append_user_message`, then `append_assistant_message`) for agent turns, and, for `/pin` and `/report` pairs, `backend/store/global_chat_crud.py :: append_global_chat_messages`, which shares `backend/store/crud.py :: _insert_chat_message_pair` with the project path — both writers are parameterized by table name. `chat_move.py` copies rows when a chat moves. No eviction or cap; same unbounded growth as the project message table.

---

### table-study_detail_cache

Cached expensive per-study reads from the Qiita PostgreSQL database — prep templates, artifacts, the artifact provenance graph, and sample metadata. This is the busiest table in the store and the one the COALESCE upsert pattern exists for.

| Name | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `study_id` | INTEGER | no (PK) | — | Qiita study ID. |
| `preps_json` | TEXT | yes | — | JSON array of prep templates. |
| `artifacts_json` | TEXT | yes | — | JSON array of artifacts. |
| `samples_context` | TEXT | yes | — | Flattened sample metadata as prose, for LLM prompt injection. |
| `cached_at` | TEXT | yes | — | Last write of *any* column. Drives the TTL check. |
| `full_samples_json` | TEXT | yes | — | *(migration)* Sample metadata rows, as many as the writing fetch's limit allowed. |
| `full_samples_limit` | INTEGER | yes | — | *(migration)* The limit that fetch used. `helpers/qiita_fetch.py` reuses the cached rows when this is at least the limit asked for, or when that fetch returned fewer rows than this limit (the study has no more). |
| `artifact_graph_json` | TEXT | yes | — | *(migration)* Artifact/job provenance graph nodes. |
| `prep_metadata_json` | TEXT | yes | — | *(migration)* Map of `str(prep_template_id)` → per-prep metadata summary. |
| `samples_json` | TEXT | yes | — | *(migration)* Sample list capped at 200 rows, for the study-detail modal. |
| `total_samples` | INTEGER | yes | — | *(migration)* True total sample count, uncapped, paired with `samples_json`. |
| `sample_files_json` | TEXT | yes | — | *(migration)* **Unused since 2026-09-24.** Held the per-sample FASTQ/FASTA availability map from 2026-09-13; its partial writes poisoned this table's preps/artifacts reads (TKT-086), so the map moved to [`study_sample_files_cache`](#table-study_sample_files_cache). Nothing reads or writes the column; the ALTER stays so old and new databases migrate alike. |

**Keys/constraints:** PK on `study_id`. No FK — `study_id` points into PostgreSQL.

**Writes owned by:** `backend/store/cache.py :: upsert_study_detail_cache`. Callers span `backend/helpers/study_detail.py`, `backend/helpers/workspace_studies.py`, `backend/helpers/qiita_fetch.py`, `backend/helpers/llm_helpers.py`, and `backend/helpers/merge_helpers.py` — each writing a different subset of columns. No route calls the cache directly.

**Lifecycle:** TTL of **6 hours**, checked on read in `backend/store/cache.py :: get_study_detail_cache` against `_STUDY_DETAIL_CACHE_TTL_HOURS`. The constant is hardcoded — **not** environment-tunable. Expiry is lazy and read-side only: an expired row is not deleted, it is merely reported as a miss, and the next write overwrites it in place. Nothing sweeps this table, so it grows to one row per study ever viewed. An unparseable `cached_at` is treated as a hit, not a miss (`store/cache.py :: _fresh` returns `True` from its `except`).

`backend/helpers/study_detail.py :: _load` layers a second, content-based staleness check on top of the TTL: it refetches the artifact graph when the cached one is empty, when its first artifact node lacks `filepaths`, `visibility` or `paths_v`, or when its first job node lacks `command_params`. That is schema-drift detection inside a JSON blob, not a database concern — but it is the reason a cached row can be discarded before its 6 hours are up.

---

### table-chat_pinned_studies

Studies explicitly attached to a chat so they are always included in that chat's LLM context, regardless of what the model searches for.

| Name | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `chat_id` | TEXT | no (PK part) | — | Target chat. Polymorphic — see below. |
| `chat_scope` | TEXT | no (PK part) | — | `'project'` or `'global'`. Disambiguates which table `chat_id` refers to. |
| `study_id` | INTEGER | no (PK part) | — | Pinned Qiita study ID. |
| `pinned_at` | TEXT | yes | — | Pin timestamp; the display sort key (`ORDER BY pinned_at ASC`). |
| `study_title` | TEXT | yes | — | *(migration)* The study's title at pin time, so the composer chip names it without a PostgreSQL round trip. NULL on rows pinned before the column; readers fall back to the bare ID. |

**Keys/constraints:** composite PK `(chat_id, chat_scope, study_id)`, which makes re-pinning idempotent at the database level in addition to the Python-level check.

**No foreign key exists on this table.** `chat_id` refers to `project_chats` when `chat_scope = 'project'` and to `global_chats` when `chat_scope = 'global'`. SQLite cannot express a conditional foreign key, so the relationship is application-enforced by `backend/store/cache.py :: _normalize_scope`, which coerces any unrecognized scope value to `SCOPE_PROJECT` rather than rejecting it.

**Writes owned by:** `backend/store/cache.py` — `pin_study_to_chat`, `unpin_study_from_chat`. Pins are written only through `backend/helpers/qiita_fetch.py :: _pin_studies_validated`, which serves the `/pin` command flow, the pin routes and the agentic `pin_study` tool; unpins come from the unpin routes (`helpers/request_utils.py`). `backend/store/crud.py :: remove_study_from_project` deletes a removed study's pins in the project's chats, and `chat_move.py` re-points `chat_scope` when a chat moves. Project-scope reads (`cache.py :: _load_pinned_study_meta`) join the chat's project and its current studies, so a pin for a study no longer in the project never surfaces.

**Lifecycle:** capped at **10 pins per chat** by `PINNED_STUDIES_PER_CHAT_CAP` in `backend/store/cache.py`. The cap is enforced by a read-then-write in `pin_study_to_chat`: it loads existing pins, returns `True` early if the study is already pinned, returns `False` if the count is at the cap, then inserts. Since the check and the insert are separate statements without an explicit transaction, two concurrent pins on the same chat can both pass the cap check — the composite PK prevents duplicates but not a count of 11.

**Orphan behavior:** deleting a chat does not remove its pins, because no FK cascade reaches this table. Orphan rows are harmless in practice — reads are always keyed by a live `chat_id` — but they accumulate and nothing collects them.

---

### table-merge_workspaces

A named scratch space collecting up to 5 studies whose BIOM artifacts will be merged.

| Name | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `workspace_id` | TEXT | no (PK) | — | 12-char UUID prefix (`str(uuid.uuid4())[:12]`) — wider than the 8-char IDs used elsewhere. |
| `user_id` | TEXT | no | — | Owner. |
| `name` | TEXT | no | — | Display name. Not defaulted in the store layer, unlike `projects.name`. |
| `created_at` | TEXT | yes | — | Creation timestamp. |
| `updated_at` | TEXT | yes | — | Bumped on every study add/remove/update and on rename. |

**Keys/constraints:** PK on `workspace_id`. `user_id` is not an FK.

**Writes owned by:** `backend/store/merge_crud.py` — `create_workspace`, `rename_workspace`, `delete_workspace`, plus `updated_at` bumps from the study mutators.

**Lifecycle:** cascades to `merge_workspace_studies`, but **not** to `merge_jobs` — that FK is `ON DELETE SET NULL`, so deleting a workspace preserves its job history with a null `workspace_id`. That is intentional: a completed merge's result file outlives the workspace that produced it.

---

### table-merge_workspace_studies

The studies in a merge workspace, with the artifact and sample selections that parameterize the merge.

| Name | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `workspace_id` | TEXT | no (PK part) | — | Owning workspace. |
| `study_id` | INTEGER | no (PK part) | — | Qiita study ID. |
| `study_title` | TEXT | yes | — | Denormalized title. |
| `data_types` | TEXT | yes | — | Denormalized data types. |
| `num_samples` | INTEGER | yes | — | Denormalized sample count. |
| `chosen_artifact_id` | INTEGER | yes | — | **Legacy** single-artifact selection. Kept in sync for old readers. |
| `sample_filter` | TEXT | yes | — | JSON-encoded list of sample IDs, or a raw filter string. |
| `added_at` | TEXT | yes | — | Add timestamp; the list sort key. |
| `chosen_artifact_ids` | TEXT | yes | — | *(migration)* JSON array — the current multi-artifact selection. |

**Keys/constraints:** composite PK `(workspace_id, study_id)`. FK `workspace_id → merge_workspaces(workspace_id) ON DELETE CASCADE`.

**Writes owned by:** `backend/store/merge_crud.py` — `add_study_to_workspace` (enforces `_MAX_STUDIES = 5` with the same non-atomic read-then-write shape as the pin cap), `remove_study_from_workspace`, `update_workspace_study`.

**Lifecycle:** bounded at 5 rows per workspace; cascades on workspace delete. `chosen_artifact_id` and `chosen_artifact_ids` are written together by `update_workspace_study`, which sets the legacy column to `ids_list[0]`. Reads normalize through `backend/store/merge_crud.py :: _hydrate_study`, which prefers the JSON list and falls back to wrapping the legacy scalar — so pre-migration rows keep working without a data backfill.

---

### table-merge_jobs

One asynchronous merge execution: its status, its result path, and a frozen snapshot of the workspace it ran against.

| Name | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `job_id` | TEXT | no (PK) | — | Full UUID (not truncated, unlike other IDs here). |
| `workspace_id` | TEXT | yes | — | Source workspace. Nulled if that workspace is deleted. |
| `user_id` | TEXT | no | — | Owner. Enforced on every read so a poll or download cannot leak another user's job. |
| `status` | TEXT | no | `'pending'` | Job state. One of the schema's few column-level DEFAULTs; the others are `auth_sessions.source` (`'paste'`) and the `DEFAULT 0` on the four chat flags and on `aggregation_studies.rows_v`. |
| `error_message` | TEXT | yes | — | Failure detail. |
| `result_path` | TEXT | yes | — | Filesystem path to the merged output archive. |
| `workspace_snap` | TEXT | yes | — | JSON snapshot of the workspace's studies at submit time, so the job is reproducible after the workspace changes. |
| `created_at` | TEXT | yes | — | Submit timestamp; the list sort key. |
| `updated_at` | TEXT | yes | — | Last status transition. |

**Keys/constraints:** PK on `job_id`. FK `workspace_id → merge_workspaces(workspace_id) ON DELETE SET NULL` — the only non-CASCADE foreign key in the schema. `user_id` is not an FK.

**Writes owned by:** `backend/store/merge_crud.py` — `create_merge_job`, `update_merge_job_status`. Status transitions are driven from `backend/routes/merge_routes.py`.

**Lifecycle:** rows are never deleted, and nothing cleans up the files at `result_path`. Job history and merge output both accumulate indefinitely. `update_merge_job_status` writes `error_message` and `result_path` unconditionally (not COALESCEd), so a transition that omits them clears whatever was there.

---

### table-chat_exports

A CSV / TSV made from a chat by the `export_table` tool (`helpers/export_tools.py`, added 2026-10-09), downloaded from `GET /api/chat-exports/<export_id>.<csv|tsv>`.

| Name | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `export_id` | TEXT | no (PK) | — | 12-char UUID prefix. |
| `user_id` | TEXT | no | — | Owner; the download route serves only them. |
| `chat_id` / `chat_scope` | TEXT | no | — | The chat that made it (`global` or `project`). |
| `name` | TEXT | no | — | The file name, sanitized, without extension. |
| `source` | TEXT | no | — | `samples`, `files` or `rows` (an `aggregation` export stores nothing). |
| `spec_json` | TEXT | yes | — | The parameters of a `samples` / `files` export (study, prep, data type, columns, artifact / file type), rebuilt at each download. |
| `rows_json` | TEXT | yes | — | `{columns, rows}` of a model-written `rows` export (≤ 2,000 × 50). |
| `created_at` | TEXT | yes | — | Creation timestamp. |

**Keys/constraints:** PK on `export_id`; index on `(chat_id, chat_scope)`.

**Writes owned by:** `backend/store/export_crud.py` (`create_export`). `delete_chat_exports` runs inside the chat-delete transactions (`crud.delete_chat`, `crud.delete_project`, `global_chat_crud.delete_global_chat`), next to `delete_chat_aggregations`; `chat_move.py` moves its `chat_scope` with the chat.

---

### table-biom_sample_cache

Sample IDs extracted from a BIOM artifact file. Caches an expensive file parse, not a database query.

| Name | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `artifact_id` | INTEGER | no (PK) | — | Qiita artifact ID. |
| `num_samples` | INTEGER | yes | — | Sample count, denormalized from the ID list. |
| `sample_ids_json` | TEXT | yes | — | JSON array of sample IDs. |
| `cached_at` | TEXT | yes | — | Last write. Recorded but **never read** — there is no TTL check. |

**Keys/constraints:** PK on `artifact_id`. No FK — `artifact_id` points into PostgreSQL.

**Writes owned by:** `backend/store/cache.py :: upsert_biom_sample_cache`, called from `backend/helpers/biom_samples.py`.

**Lifecycle:** **permanent.** Unlike `study_detail_cache`, this table has no TTL — `backend/store/cache.py :: get_biom_sample_cache` returns any row it finds without checking age. That is correct rather than an oversight: Qiita artifacts are immutable, so a given `artifact_id` always names the same file with the same samples and a cached parse can never go stale. Its upsert overwrites all three columns unconditionally, safe for the same reason.

---

### table-study_sample_files_cache

Per-sample sequence-file availability of one study, for the Sample Aggregation tab (added 2026-09-24).

| Name | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `study_id` | INTEGER | no (PK) | — | Qiita study ID. |
| `sample_files_json` | TEXT | yes | — | `helpers/sample_files.encode` of `{sample_id: [(data_type, processing, fastq, fasta), ...]}` — one entry per data type × processing step the sample has a file in; `fastq` 2 (paired) / 1 (single) / 0, `fasta` 1 / 0. Labels are interned: `{"v": 2, "dt": [...], "proc": [...], "s": {sample_id: [[dt_index, proc_index, fastq, fasta], ...]}}`, about 0.3 MB for AGP. Only samples with at least one file appear. |
| `cached_at` | TEXT | yes | — | Last write; drives the 6 h TTL. |

**Keys/constraints:** PK on `study_id`. No FK — `study_id` points into PostgreSQL.

**Writes owned by:** `backend/store/cache.py :: upsert_study_sample_files_cache`, called only by `backend/helpers/sample_files.py :: get_sample_files`. Unconditional upsert of both columns.

**Lifecycle:** **6 h TTL**, checked on read in `get_study_sample_files_cache` with the same `_fresh()` helper as `study_detail_cache`. A row whose JSON is not format `"v": 2` (including the old `{sample_id: [fastq, fasta]}` shape) decodes to `None` and is recomputed. Why its own table rather than a `study_detail_cache` column: that table's single row-wide `cached_at` gave the map no real TTL, and its partial insert created rows the study modal read as a zero-prep cache hit (TKT-086). Here no other writer can renew or poison it. A per-worker 10-minute memo sits in front of it.

---

### table-study_human_reads_cache

Which of a study's candidate artifacts Qiita flags (`Artifact.has_human`) as possibly holding human reads, whose files `helpers/artifact_access.py` then shows only to the study's owner, shared users and admins. Reading this takes seconds on a large study, so it is cached; per-viewer rights are never cached.

| Name | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `study_id` | INTEGER | no (PK) | — | Qiita study ID. |
| `candidates_json` | TEXT | yes | — | JSON array of the candidate artifact IDs the check covered. |
| `human_json` | TEXT | yes | — | JSON array of the IDs among them that are flagged. |
| `cached_at` | TEXT | yes | — | Last write; drives the 6 h TTL. |

**Keys/constraints:** PK on `study_id`. No FK — `study_id` points into PostgreSQL.

**Writes owned by:** `backend/store/cache.py :: upsert_study_human_reads_cache`, called only by `backend/helpers/artifact_access.py :: human_read_artifact_ids`. Unconditional upsert.

**Lifecycle:** **6 h TTL**, checked on read in `get_study_human_reads_cache` with the same `_fresh()` helper. The candidates themselves are read live on every call, and a cached row is used only when it already covers all of them; a new candidate triggers a fresh check.

---

### table-aggregations

A user's named Sample Aggregation — a set of samples grouped by study, exported as one list of per-sample sequence files (`GET /api/aggregations/<id>/export.<csv|tsv|xlsx>`).

| Name | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `aggregation_id` | TEXT | no (PK) | — | `str(uuid4())[:12]`. |
| `user_id` | TEXT | no | — | Owner. Every read and write is scoped by it. |
| `name` | TEXT | no | — | Display name; inline-renamed in the tab. |
| `created_at` | TEXT | yes | — | UTC ISO-8601. |
| `updated_at` | TEXT | yes | — | Bumped by every mutation (`_touch`), including sample toggles. |
| `file_filter_json` | TEXT | yes | — | *(migration)* **Unused since 2026-09-30.** Held one Data type / Processing / Artifact filter for the whole aggregation; the filter is now per study (`aggregation_studies.file_filter_json`). Bootstrap copies any value left here to the aggregation's studies, without artifact picks, then nulls it (`store/db.py :: _move_aggregation_filters_to_studies`). |
| `chat_id` | TEXT | yes | — | *(migration, 2026-10-02)* Set while this is a chat's temporary aggregation (`helpers/aggregation_tools.py`); NULL once saved (`save_chat_aggregation`). |
| `chat_scope` | TEXT | yes | — | *(migration)* `global` or `project`, with `chat_id`. |

**Keys/constraints:** PK on `aggregation_id`; index `idx_aggregations_user (user_id, updated_at DESC)` serves the list view; `idx_aggregations_chat (chat_id, chat_scope)` finds a chat's temporary one.

**Writes owned by:** `backend/store/aggregation_crud.py`.

**Lifecycle:** cascades to `aggregation_studies`, which cascades to `aggregation_files` (and the legacy `aggregation_samples`). A chat's temporary aggregation is deleted with its chat (`delete_chat`, `delete_global_chat`, `delete_project`, each only when it matched the caller's own chat) and follows the chat in `chat_move`.

---

### table-aggregation_studies

One row per study in an aggregation — a header snapshot taken from the Browse card at add time, so the tab renders the same card without a Qiita round trip.

| Name | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `aggregation_id` | TEXT | no (PK, FK) | — | → `aggregations`. |
| `study_id` | INTEGER | no (PK) | — | Qiita study ID. |
| `study_title` | TEXT | yes | — | Snapshot. |
| `data_types` | TEXT | yes | — | Comma-joined, as the search rows carry it. |
| `num_samples` | INTEGER | yes | — | Number of samples of the study when it was added (sentinel excluded). |
| `num_preps` | INTEGER | yes | — | Snapshot. |
| `fastq_artifact_count` | INTEGER | yes | — | `per_sample_FASTQ` + `FASTA` artifacts at add time (`helpers/fastq_manifest.count_fastq_artifacts`). Column name predates the FASTA branch. |
| `study_abstract` | TEXT | yes | — | Snapshot (ALTER 31). |
| `pi_name` | TEXT | yes | — | Snapshot (ALTER 32). |
| `pi_affiliation` | TEXT | yes | — | Snapshot (ALTER 33). |
| `year` | INTEGER | yes | — | Year the study was added to Qiita, `first_contact` (ALTER 34). |
| `is_gold` | INTEGER | yes | — | 0/1 (ALTER 35). |
| `added_at` | TEXT | yes | — | Insert time; the tab orders by it. |
| `rows_v` | INTEGER | yes | `0` | *(migration)* `1` = this study's selection lives in `aggregation_files`; `0` = still the legacy per-sample `aggregation_samples`, converted lazily by `migrate_study_rows` the first time a route needs it. New studies are created with `1`. |
| `file_rows` | INTEGER | yes | — | *(migration)* How many `(sample, artifact)` rows the study had when added / migrated — the "K / N rows" badge's denominator; NULL until migrated. |
| `file_filter_json` | TEXT | yes | — | *(migration, ALTER 37)* This study's `{"data_types": [...], "processing": [...], "artifacts": [...]}` — its sample-table toolbar pickers; empty or NULL = any. Narrows only this study's table and its rows in the export. Exposed as `studies[].file_filter` by `_studies`; written by `set_study_file_filter`. Kept when the study is re-added. |

**Keys/constraints:** composite PK `(aggregation_id, study_id)` — `INSERT OR IGNORE` makes re-adding a study idempotent; FK → `aggregations` `ON DELETE CASCADE`.

**Writes owned by:** `backend/store/aggregation_crud.py :: add_study_to_aggregation` / `remove_study_from_aggregation` / `set_study_file_filter`. The route enforces the 50-study cap.

**Lifecycle:** cascades to `aggregation_files` (and the legacy `aggregation_samples`).

---

### table-aggregation_files

Per-row selection: a row means "this (sample, artifact) file row is checked". The artifact fixes the prep (`qiita.preparation_artifact`, one prep per artifact), so a row also names its prep without storing it. Adding a study inserts every `(sample, artifact)` of its availability map; the tab's checkboxes add and delete rows.

| Name | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `aggregation_id` | TEXT | no (PK, FK) | — | → `aggregation_studies`. |
| `study_id` | INTEGER | no (PK, FK) | — | → `aggregation_studies`. |
| `sample_id` | TEXT | no (PK) | — | Qiita sample ID, stored as given. |
| `artifact_id` | INTEGER | no (PK) | — | Qiita artifact ID — the sample's file in this artifact. |
| `added_at` | TEXT | yes | — | Insert time. |

**Keys/constraints:** composite PK `(aggregation_id, study_id, sample_id, artifact_id)`; **composite FK** `(aggregation_id, study_id)` → `aggregation_studies(aggregation_id, study_id)` `ON DELETE CASCADE` (a chain: aggregation → studies → rows). No separate index: the PK autoindex's prefix serves the per-study count, the per-page `IN (…)` lookup on `sample_id` and the per-study delete.

**Writes owned by:** `backend/store/aggregation_crud.py :: add_study_to_aggregation` (bulk `executemany`, only when the study row was freshly inserted — re-adding a study must not re-check what the user unchecked), `set_aggregation_rows` (add / remove / clear) and `migrate_study_rows`.

**Lifecycle:** follows its study row. Scale: American Gut (10317) is ~109,800 rows; a whole-study insert takes well under a second.

---

### table-aggregation_samples (legacy)

*Replaced by `aggregation_files` on 2026-09-30; kept so old databases migrate.* Per-sample membership: a row meant "this sample is checked". A study with `rows_v = 0` still counts its checked samples from here; `migrate_study_rows` turns them into `aggregation_files` rows (one per artifact the sample has) the first time a route needs the study, then deletes them. Same columns as before, minus `artifact_id`: `aggregation_id`, `study_id`, `sample_id`, `added_at`; PK `(aggregation_id, study_id, sample_id)`; composite FK → `aggregation_studies` `ON DELETE CASCADE`.

---

### table-users

One row per person. `user_id` is opaque and owns all their data; the normalized `email` is the link both logins resolve through, so classic Qiita and qiita-miint reach the same account for the same email (`store/auth_store.py`, [`02-authentication.md`](02-authentication.md#one-account-per-email)).

| Name | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `user_id` | TEXT | no (PK) | — | The value that lands in every `user_id` ownership column. New accounts: `"q"` + 16 hex characters (`secrets.token_hex(8)`). Accounts from the qiita-miint-only era keep their old `str(principal_idx)`. |
| `email` | TEXT | yes | — | The account's email, normalized by `helpers/emails.py :: normalize_email` (stripped, ASCII only, lowercased). `UNIQUE`. Both logins look the account up by it. `NULL` only for a row the migration couldn't give one (an email another row kept, or one that fails the rule). |
| `user_level` | TEXT | yes | — | Classic Qiita's level name (`user`, `admin`, …) as of the last classic login. `NULL` until the account signs in with classic Qiita; a qiita-miint login leaves it unchanged. |
| `principal_idx` | INTEGER | yes | — | The qiita-miint principal. Recorded by the account's first qiita-miint login when no other row holds it. A later qiita-miint login with this email but a *different* principal is refused (409). Matching never uses it: a principal whose email changed reaches the new email's account. `NULL` until the account signs in with qiita-miint (or when its principal was already held). |
| `created_at` | TEXT | yes | — | First login (or the migrated row's original value). |
| `updated_at` | TEXT | yes | — | Last change. |
| `last_login_at` | TEXT | yes | — | Last successful login, either way. |

**Keys/constraints:** PK on `user_id`; `UNIQUE` on `email` (multiple `NULL`s allowed); partial unique index `idx_users_principal` on `principal_idx` `WHERE principal_idx IS NOT NULL`. Referenced by `auth_sessions.user_id` — the only declared FK pointing at this table. The ownership tables point here by convention only.

**Writes owned by:** `backend/store/auth_store.py :: resolve_user`, on every successful login or connect, matching by email only: a row with the email → refresh `updated_at`, `last_login_at`, `user_level` (classic) and record `principal_idx` (qiita-miint, if unset and unheld; a different recorded principal raises `PrincipalMismatch` and writes nothing); else insert a new row, with the principal unless another row holds it. `email` is never changed after insert. A concurrent first login that loses a `UNIQUE` race (email or principal) rolls back and is retried once, which finds the winner's row. Rows are never deleted; deleting one would cascade its `auth_sessions` but leave its projects, chats, workspaces, and jobs behind, since those have no FK.

**Shape history:** pre-authentication (`username` / `password_hash`, moved aside by `_reconcile_legacy_users_table`) → qiita-miint (`principal_idx NOT NULL`, `email`, `system_role`, `scopes`, `profile_complete`; production until 2026-10) → classic_v1 (`qiita_email`, `user_level`, `principal_idx`, `miint_email`; only where this branch's earlier commit ran) → one account per email (above, rebuilt by `_migrate_users_to_email_v1`). See [Migration history](#migration-history).

---

### table-auth_sessions

Server-side sessions, from either login. Each row holds the CSRF token bound to that session and, for a classic-Qiita session, a fingerprint of the account's password hash. No password, hash, or Qiita / qiita-miint token is stored.

| Name | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `session_hash` | TEXT | no (PK) | — | `hashlib.sha256(raw_token).hexdigest()`. See below. |
| `user_id` | TEXT | no | — | Session owner. |
| `pat_encrypted` | TEXT | no | — | Legacy column (qiita-miint); always `''`. Bootstrap scrubs any non-empty legacy ciphertext. |
| `token_idx` | TEXT | yes | — | Legacy column (qiita-miint); always `NULL`. |
| `source` | TEXT | no | `'paste'` | How the session was created: `'qiita-classic'` (`POST /api/auth/login`) or `'qiita-miint'` (`POST /api/auth/connect`). Production's sessions from before 2026-10 say `'paste'` (the qiita-miint login of that time). Only `'qiita-classic'` sessions are re-checked against Qiita. A session whose method (`qiita-classic` → classic; `qiita-miint`, `paste` → miint) is switched off in `QIITA_EXPLORE_LOGIN_METHODS` is revoked by the middleware on its next request. |
| `pat_expires_at` | TEXT | yes | — | Legacy column; always `NULL`. |
| `csrf_token` | TEXT | no | — | Per-session CSRF token, 32 bytes url-safe. |
| `created_at` | TEXT | yes | — | Session start. |
| `last_seen_at` | TEXT | yes | — | Informational; throttled updates only. |
| `last_verified_at` | TEXT | yes | — | When the account was last verified. Set at login or connect; for a classic session, refreshed by `mark_session_verified` when a re-check against classic Qiita (due every 5 minutes) passes. |
| `absolute_expires_at` | TEXT | no | — | Hard ceiling. Never extended. |
| `revoked_at` | TEXT | yes | — | Set on logout, session replacement, or — on every session of the account, qiita-miint ones included — when a classic session's re-check fails. The `users` migration leaves it alone. A non-null value fails the session lookup. |
| `password_fp` | TEXT | yes | — | *(migration)* Classic sessions: SHA-256 of the account's bcrypt hash at login. A re-check that finds a different hash — the password was changed on Qiita — or a `NULL` here revokes a classic session. Always `NULL` on a qiita-miint session, which is never re-checked. |

**Keys/constraints:** PK on `session_hash`. FK `user_id → users(user_id) ON DELETE CASCADE`.

**The raw session token is never stored.** `backend/store/auth_store.py :: create_session` generates a 32-byte url-safe token, returns it to the caller for the cookie, and persists only its SHA-256 digest as the primary key. Lookup in `get_session_by_token` re-hashes the incoming cookie and probes by that digest (joining `users` for `email`, which the classic re-check reads). A database compromise therefore yields no usable session cookies.

**Writes owned by:** `backend/store/auth_store.py` — `create_session`, `touch_session`, `mark_session_verified`, `revoke_session`, `revoke_user_sessions` (every live session of one `user_id`), `purge_expired_sessions`. The `users` migration (`backend/store/db.py :: _migrate_users_to_email_v1`) does not touch sessions.

**Lifecycle:**

1. **Absolute** — `absolute_expires_at`, set at creation to now + `AUTH_SESSION_ABSOLUTE_TTL_SECONDS` (default 24 hours). `touch_session` must never extend this.
2. **Revocation** — `revoked_at`, set by logout, when a successful login or connect replaces the prior session, or — for every session of the account, via `revoke_user_sessions` — when the Qiita re-check of one of its classic sessions in `helpers/auth_middleware.py` finds the account gone, unverified, or its password changed.

There is deliberately **no idle expiry**. `last_seen_at` is informational only; `touch_session` throttles its writes (~5 min) rather than issuing an `UPDATE` on every request.

Expiry and revocation are evaluated read-side in `get_session_by_token`, which returns `None` for either. Notably, a malformed or missing timestamp also returns `None` (`except (KeyError, ValueError)`) — the auth path fails closed, unlike the study cache's TTL check, which fails open.

`purge_expired_sessions` runs on every successful login or connect. It hard-deletes rows past absolute expiry, and revoked rows whose `revoked_at` is more than 7 days old (kept that long for audit).

---

## Indexes

The indexes below are created inside the `executescript` in `backend/store/db.py :: _create_schema`, as `CREATE INDEX IF NOT EXISTS` — except two. `idx_aggregations_chat` is created after the ALTERs, because its columns come from them. `idx_users_principal` is created by `_bootstrap` (`CREATE UNIQUE INDEX IF NOT EXISTS`) only once `users` has the current shape, after the `users` migration (which also creates it after its rebuild); an older `users` table may lack the column.

| Name | Table | Columns | Query it serves |
|---|---|---|---|
| `idx_projects_user_updated` | `projects` | `user_id, updated_at DESC` | `backend/store/crud.py :: list_projects` — the sidebar project list, `WHERE user_id = ? ORDER BY updated_at DESC, created_at DESC`. Covers the filter and the leading sort key; `created_at` is only a tie-breaker. |
| `idx_project_studies_project` | `project_studies` | `project_id, updated_at DESC` | `backend/store/crud.py :: _load_project_studies` filters on `project_id`. Note the query orders by `added_at DESC, study_id ASC`, **not** `updated_at` — so only the leading `project_id` column of this index is actually used, and the sort still requires a pass. |
| `idx_project_studies_study` | `project_studies` | `study_id` | Reverse lookup: which projects contain a given study. No query in the store layer uses this — it is the composite PK's missing second half, available for ad-hoc and cross-project queries. |
| `idx_project_chats_project_updated` | `project_chats` | `project_id, updated_at DESC` | `backend/store/crud.py :: _load_project_chats` and `list_chats` — `WHERE project_id = ?` (plus `user_id` in `list_chats`) `AND COALESCE(is_archived, 0) = 0` unless archived chats are asked for, `ORDER BY COALESCE(is_pinned, 0) DESC, pinned_at DESC, updated_at DESC, created_at DESC`. Only the leading `project_id` column helps; the sort needs its own pass. |
| `idx_global_chats_user_updated` | `global_chats` | `user_id, updated_at DESC` | `backend/store/global_chat_crud.py :: list_global_chats` — `WHERE user_id = ? AND COALESCE(is_archived, 0) = 0` (unless archived chats are asked for), with the same pinned-first `ORDER BY`. Only the leading `user_id` column helps; the sort needs its own pass. |
| `idx_chat_pins` | `chat_pinned_studies` | `chat_id, chat_scope` | `backend/store/cache.py :: _load_pinned_study_meta` — `WHERE chat_id = ? AND chat_scope = ?`. Redundant with the leading two columns of the composite PK; SQLite can serve this query from either. |
| `idx_merge_ws_user` | `merge_workspaces` | `user_id, updated_at DESC` | `backend/store/merge_crud.py :: list_workspaces` — `WHERE user_id = ? ORDER BY updated_at DESC`. Exact match. |
| `idx_merge_jobs_ws` | `merge_jobs` | `workspace_id, created_at DESC` | `backend/store/merge_crud.py :: list_merge_jobs` — `WHERE workspace_id = ? AND user_id = ? ORDER BY created_at DESC`. Covers the workspace filter and the sort; the `user_id` predicate is a residual check. |
| `idx_merge_jobs_user` | `merge_jobs` | `user_id, created_at DESC` | No store-layer query filters `merge_jobs` by `user_id` alone — `get_merge_job` uses the PK plus a `user_id` residual, and `list_merge_jobs` leads with `workspace_id`. This index appears to be provisioned for a per-user job history view that does not exist yet. |
| `idx_aggregations_user` | `aggregations` | `user_id, updated_at DESC` | `backend/store/aggregation_crud.py :: list_aggregations` — `WHERE user_id = ? ORDER BY updated_at DESC`. Exact match. |
| `idx_aggregations_chat` | `aggregations` | `chat_id, chat_scope` | `backend/store/aggregation_crud.py :: get_chat_aggregation` (`WHERE user_id = ? AND chat_id = ? AND chat_scope = ?`) and `delete_chat_aggregations` — finding a chat's temporary aggregation. |
| `idx_chat_exports_chat` | `chat_exports` | `chat_id, chat_scope` | `backend/store/export_crud.py :: delete_chat_exports` and `chat_move.py`'s scope update — `WHERE chat_id = ? AND chat_scope = ?`. |
| `idx_users_principal` | `users` | `principal_idx` `WHERE principal_idx IS NOT NULL` (`UNIQUE`) | `backend/store/auth_store.py :: resolve_user` — `WHERE principal_idx = ?` (the "already held" check before recording a principal). Its real job is the constraint: at most one account per qiita-miint principal. |
| `idx_auth_sessions_user` | `auth_sessions` | `user_id` | Serves the `ON DELETE CASCADE` from `users`, and `backend/store/auth_store.py :: revoke_user_sessions` (`WHERE user_id = ? AND revoked_at IS NULL`). No store-layer read queries sessions by `user_id`. |
| `idx_auth_sessions_expiry` | `auth_sessions` | `absolute_expires_at` | `backend/store/auth_store.py :: purge_expired_sessions` — `WHERE absolute_expires_at < ? OR (revoked_at IS NOT NULL AND revoked_at < ?)`. The `OR` on an unindexed `revoked_at` means the sweep may scan the table anyway, which is fine at its size. The one index in the schema that exists purely for a maintenance sweep rather than a user-facing read. |

There are no expression indexes. The one partial index is `idx_users_principal`. Beyond those implied by primary keys, the `UNIQUE` indexes are `idx_users_principal` and SQLite's automatic one for `users.email` (2026-10).

---

## The login limiter file

The login limits ([`02-authentication.md`](02-authentication.md#brute-force-limits-built-not-to-lock-people-out)) live in a **separate SQLite file**, not in `projects.db`, so login writes never contend with chat writes on `/ddn_scratch`. `backend/helpers/login_limiter.py` owns it entirely.

**Location:** `QIITA_EXPLORE_LIMITER_DB`, defaulting to `qiita_explore-<uid>/login_limiter.db` under the system temp directory (`tempfile.gettempdir()`). Production should set it explicitly, on barnacle's **local** disk. The folder is created `0700` and the file set to `0600`; if either is owned by another user or is group- or world-writable, the limiter refuses it (barnacle is multi-user, and a planted or shared file could hand out device rows or wipe the counters). Every call opens its own connection (`isolation_level=None`, `busy_timeout` 1 s, default rollback journal) and creates the tables if missing. If the file can't be used, login answers **503** — the limiter fails closed.

**No raw emails or IPs.** Every key and token is a SHA-256 hex digest.

### limiter-attempts

| Name | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `key` | TEXT | no (PK) | — | `e:` + SHA-256 of the normalized email, or `c:` + SHA-256 of the client IP. |
| `window_start` | REAL | no | — | Unix time the current 15-minute window began. |
| `count` | INTEGER | no | — | Attempts reserved in this window (bumped before any bcrypt work). For a client key, a success takes its own attempt back off, so it counts failures. |
| `blocked_until` | REAL | no | `0` | Unix time before which this key is refused: the per-email delay (2^(n−5) s, at most 5 min) or the per-client 15-minute block (set at 30). |

A success deletes the email's row, and decrements the client's (clearing a block that attempt set). Attempts made through a known device touch neither. A reservation after the window has lapsed starts a fresh one.

### limiter-devices

| Name | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `token_hash` | TEXT | no (PK) | — | SHA-256 of the random known-device cookie value. |
| `email_key` | TEXT | no | — | The `e:` key of the account it logged into; a device only exempts that account. |
| `expires` | REAL | no | — | Unix time, 30 days after the last login from this browser. |
| `failures` | INTEGER | no | `0` | Attempts through this device since its last success. At 10 (`DEVICE_MAX_FAILURES`) the device stops exempting the account; the next success through the normal limits deletes it and issues a new token. |

### limiter-used_challenges

| Name | Type | Null | Default | Meaning |
|---|---|---|---|---|
| `challenge_hash` | TEXT | no (PK) | — | SHA-256 of a sign-in challenge that has been used ([sealed sign-in](02-authentication.md#secrets-sealed-in-the-browser)). |
| `expires` | REAL | no | — | The challenge's own expiry (Unix time). |

`consume_challenge` decides each use in one `BEGIN IMMEDIATE` transaction, with one clock reading: expired → refused; already present → a replay, refused; otherwise inserted. Rows are pruned only five minutes past their expiry, so pruning can never race a late replay.

**Lifecycle:** each reservation and success is one `BEGIN IMMEDIATE` transaction. On about one reservation in fifty, it prunes attempt rows whose window began over 24 hours ago and that aren't blocking anything, and expired devices.

---

## Migration history

Everything below runs on **every** import of `store`, in this exact order, inside `_bootstrap()`: steps 1–3 in `_create_schema()`, then step 4, then `idx_users_principal` (see [Indexes](#indexes)), then step 5.

### 1. `_reconcile_legacy_users_table(conn)`

Runs *first*, before the `executescript`, because it has to clear the way for it.

An older pre-authentication build shipped a `users` table with an unrelated shape — `username` plus `password_hash`. `CREATE TABLE IF NOT EXISTS users (...)` sees the name is taken and silently does nothing, so the new schema never materializes, and every login failed with `sqlite3.OperationalError` on a missing column. Adding the missing columns via `ALTER` would not fix it either: the legacy `username` and `password_hash` columns are `NOT NULL` with no defaults.

The reconciliation:

1. Return immediately if no `users` table exists (fresh database).
2. Return immediately unless `PRAGMA table_info(users)` shows a `username` or `password_hash` column — the pre-auth table is detected **positively**, by its own columns. (Until 2026-10-12 it tested for a missing `principal_idx` instead, which would have mistaken any later `users` shape for the pre-auth one and thrown it away.) This is the no-op path on every normal boot.
3. Guard: if `auth_sessions` exists and holds any rows, **return without touching anything** and leave it to a human. The author notes this is impossible in practice, since `upsert_user` always failed before a session could be created.
4. Otherwise: `DROP TABLE IF EXISTS auth_sessions`, `DROP TABLE IF EXISTS users_legacy_pre_auth`, then `ALTER TABLE users RENAME TO users_legacy_pre_auth`.

The rename rather than a drop is deliberate — the legacy rows are preserved non-destructively. This means a reconciled database contains a 23rd table, `users_legacy_pre_auth`, which is not part of the schema and is never read.

### 2. `conn.executescript(...)` — tables and indexes

One script creating all 22 tables and 13 of the 15 indexes with `IF NOT EXISTS` (the other two are covered under [Indexes](#indexes)). Idempotent by construction. The ordering inside the script is loosely historical: the project/chat core first, then the six original indexes, then the merge tables (each followed by its own index), then the aggregation tables, `chat_exports`, `biom_sample_cache`, `study_sample_files_cache` and `study_human_reads_cache`, then the auth pair.

### 3. Additive `ALTER TABLE` statements

Each wrapped in `try: / except Exception: pass`, in this order:

| Order | Table | Column | Added for |
|---|---|---|---|
| 1–4 | `project_studies` | `data_types TEXT`, `num_samples INTEGER`, `num_preps INTEGER`, `preps_json TEXT` | Study enrichment — lets the sidebar and LLM context show data types and sample counts without a PostgreSQL round trip. Written by `update_project_study_data`. |
| 5 | `study_detail_cache` | `full_samples_json TEXT` | Sample metadata rows, written by `backend/helpers/qiita_fetch.py`. |
| 6 | `study_detail_cache` | `full_samples_limit INTEGER` | The row limit of the fetch that wrote `full_samples_json`, so a later, larger request knows whether the cached rows are enough. |
| 7 | `study_detail_cache` | `artifact_graph_json TEXT` | Artifact/job provenance graph, written by `backend/helpers/study_detail.py`. |
| 8 | `study_detail_cache` | `prep_metadata_json TEXT` | Per-prep metadata summaries, fetched by a thread pool in `backend/helpers/study_detail.py`. |
| 9 | `study_detail_cache` | `samples_json TEXT` | Sample list capped at 200, for the study-detail modal. |
| 10 | `study_detail_cache` | `total_samples INTEGER` | True total count paired with the capped `samples_json`, so the UI can show "200 of N". |
| 11 | `merge_workspace_studies` | `chosen_artifact_ids TEXT` | Multi-artifact merge selection, superseding the scalar `chosen_artifact_id`. Old rows are handled at read time by `_hydrate_study` rather than backfilled. |
| 12–13 | `project_chat_messages`, `global_chat_messages` | `ui_payload TEXT` | Structured rendering payloads — this is what persists agentic tool-call segments across a page reload. |
| 14 | `chat_pinned_studies` | `study_title TEXT` | The pinned study's title, so the composer chip can name it without a PostgreSQL round trip. |
| 15–18 | `project_chats` | `is_pinned INTEGER DEFAULT 0`, `pinned_at TEXT`, `is_archived INTEGER DEFAULT 0`, `archived_at TEXT` | The sidebar's pin and archive flags. |
| 19–22 | `global_chats` | the same four | The same, for global chats. |
| 23–24 | `project_chat_messages`, `global_chat_messages` | `model_transcript TEXT` | The turn's normalized tool exchange, replayed to the model; NULL on older rows. |
| 25–28 | `project_chats`, `global_chats` | `compaction_summary TEXT`, `compacted_through_id INTEGER` (each) | History compaction (`helpers/chat_history.py`). |
| 29–30 | `project_chats`, `global_chats` | `context_usage TEXT` | The composer's context bar (`helpers/context_usage.py`). |
| 31–35 | `aggregation_studies` | `study_abstract TEXT`, `pi_name TEXT`, `pi_affiliation TEXT`, `year INTEGER`, `is_gold INTEGER` | Study-header snapshot so the Sample Aggregation tab renders Browse-style cards without a Qiita round trip (2026-09-12). |
| 36 | `aggregations` | `file_filter_json TEXT` | The aggregation's saved Data type / Processing filter (2026-09-24). **Unused since 2026-09-30**, when the filter moved to each study. |
| 37 | `aggregation_studies` | `file_filter_json TEXT` | Each study's own Data type / Processing / Artifact filter (2026-09-30). |
| 38–39 | `aggregation_studies` | `rows_v INTEGER DEFAULT 0`, `file_rows INTEGER` | Which store holds the study's selection (`aggregation_files` or the legacy `aggregation_samples`), and the "K / N rows" badge's denominator. |
| 40–41 | `aggregations` | `chat_id TEXT`, `chat_scope TEXT` | A chat's temporary aggregation (2026-10-02); NULL = saved. |
| 42 | `study_detail_cache` | `sample_files_json TEXT` | Per-sample FASTQ/FASTA availability map (2026-09-13). **Unused since 2026-09-24**, when the map moved to its own `study_sample_files_cache` table (TKT-086). |
| 43 | `auth_sessions` | `password_fp TEXT` | SHA-256 of the account's bcrypt hash at login, so a password changed on classic Qiita revokes the session (2026-10-12). Also in the `CREATE TABLE`. |

After the ALTERs, `_create_schema` creates `idx_aggregations_chat`, and `_move_aggregation_filters_to_studies` copies any remaining `aggregations.file_filter_json` to that aggregation's studies whose own filter is still NULL, with `artifacts` emptied, and then nulls the aggregation's value. A second boot finds nothing to move, and a study added later starts unfiltered. Last, any legacy ciphertext left in `auth_sessions.pat_encrypted` is blanked.

Seven of the 43 target `study_detail_cache`, which is why the COALESCE upsert pattern below matters so much: that table grew one column at a time, each added by a different feature with its own caller.

### 4. `_migrate_users_to_email_v1()` — the `users` rebuild (one time, 2026-10)

Runs after `_create_schema` has committed, on its **own** autocommit connection. It turns a qiita-miint-era `users` table (`principal_idx NOT NULL`, `email`, `system_role`, …; production) or a classic_v1 one (`qiita_email`, `miint_email`; only where this branch's earlier commit ran) into the one-account-per-email shape ([`table-users`](#table-users)), which `CREATE TABLE IF NOT EXISTS` can't do.

1. Return if `users` already has both an `email` and a `user_level` column (a fresh database is created that way; a migrated one has them). This is the no-op path on every normal boot.
2. `PRAGMA foreign_keys = OFF`, read back, abort unless it is 0. It has to be set *outside* a transaction (inside one it is a no-op), and with it on, `DROP TABLE users` would cascade-delete `auth_sessions`.
3. `BEGIN IMMEDIATE` — the write lock, so one gunicorn worker migrates and the others find it done. Inside the lock, re-check step 1 and `ROLLBACK` if another worker finished first.
4. Read the old rows (columns the old shape lacks read as `NULL`), classic-bound rows (non-`NULL` `qiita_email`) first, then latest `last_login_at` first. For each: `email = normalize_email(qiita_email or miint_email or email)`; an email that fails the rule, or that an earlier row already took, becomes `NULL` and the row's `user_id` is noted; a `principal_idx` an earlier row already took becomes `NULL`. `user_id`, `user_level`, `principal_idx` and the timestamps are kept. `CREATE TABLE users_new` and insert them.
5. **Sessions are not touched.** Both logins still exist and no `user_id` changes, so production's (`source = 'paste'`) sessions stay valid.
6. `DROP TABLE users`, then `ALTER TABLE users_new RENAME TO users`. Renaming the *old* table aside instead would rewrite `auth_sessions`' foreign key to point at the renamed table. Then `CREATE UNIQUE INDEX idx_users_principal … WHERE principal_idx IS NOT NULL` (the drop took the old table's copy with it).
7. `PRAGMA foreign_key_check(auth_sessions)` — the only table that references `users` — must come back empty, else everything rolls back.
8. Insert `meta.users_email_v1`, `COMMIT`.
9. After the commit, if any row was left without an email (another row kept it, or it failed the rule or was missing), log one warning listing their `user_id`s (`users migration: N account(s) left without an email — shared with another account, or not usable as one (data kept): …`).

Any exception before `COMMIT` rolls back and leaves the old table untouched; it also fails the boot, so a broken migration presents as a worker that won't start. The `UNIQUE` on `email` comes with the new `CREATE TABLE`.

### 5. `_clear_workspace_preps_v1(conn)` — one time (TKT-105)

Runs last, on a fresh connection. Workspace rows enriched before 2026-10-27 held every prep of the study in `project_studies.preps_json`, not only the preps with a public artifact. The step tries `INSERT OR IGNORE` of `meta.workspace_public_preps_v1`. If the row lands, the key was absent, so it sets `preps_json` to `NULL` on every `project_studies` row; enrichment (adding the study, or the workspace's refresh) writes back only preps with a public artifact. The insert takes the write lock first, so one worker does the clear, and on every later boot the insert is ignored and nothing else happens.

---

## The COALESCE upsert pattern

Worth understanding on its own, because it is the most reusable idea in the store and it appears in three places.

**The problem.** `study_detail_cache` holds nine live payload columns (plus the unused `sample_files_json`) filled by five different callers at five different moments. `backend/helpers/study_detail.py` fetches preps and artifacts on the first modal open; then the artifact graph; then per-prep metadata via a thread pool; then a capped sample list and `samples_context`. `backend/helpers/qiita_fetch.py` writes the full sample list and its limit on a different code path. `backend/helpers/llm_helpers.py` writes only `samples_context`; `backend/helpers/workspace_studies.py` and `backend/helpers/merge_helpers.py` write preps and artifacts when they miss, and `workspace_studies.py` also `samples_context`.

A conventional upsert forces every one of those callers to either supply all nine columns — meaning each must fetch data it does not need — or to read-modify-write, which is two round trips and a lost-update race between the four Gunicorn workers.

**The solution.** `backend/store/cache.py :: upsert_study_detail_cache` makes `None` mean "leave this column alone" by COALESCEing each field against its own existing value in the conflict branch. Abridged — the real statement does this for all nine payload columns:

```sql
INSERT INTO study_detail_cache(study_id, preps_json, artifacts_json, …, full_samples_limit, cached_at)
VALUES(?, ?, ?, …, ?, ?)
ON CONFLICT(study_id) DO UPDATE SET
    preps_json     = COALESCE(excluded.preps_json,     study_detail_cache.preps_json),
    artifacts_json = COALESCE(excluded.artifacts_json, study_detail_cache.artifacts_json),
    -- … the same for samples_context, full_samples_json, artifact_graph_json,
    --   prep_metadata_json, samples_json, total_samples, full_samples_limit …
    cached_at      = excluded.cached_at
```

`excluded.<col>` is the value the failed insert tried to write; the qualified `study_detail_cache.<col>` is what is already stored. `COALESCE` picks the first non-null, so a `None` argument yields the stored value unchanged.

A caller therefore writes exactly the columns it computed:

```python
upsert_study_detail_cache(
    study_id, None, None,
    samples_json=json.dumps(samples), total_samples=total_samples,
)
```

Those two positional `None`s are `preps_json` and `artifacts_json` — explicitly *not* overwritten. One statement, one round trip, no read-modify-write, and no race between workers writing different columns of the same row.

**Where else it appears.** `backend/store/cache.py :: update_project_study_data` uses the same shape as a plain `UPDATE ... SET col = COALESCE(?, col)` for the four `project_studies` enrichment columns. The pattern is worth reaching for whenever several independent producers fill different columns of one row.

**Three limits to keep in mind.**

First, `None` and "explicitly clear this column" become indistinguishable — there is no way to write a NULL through this interface. For a cache that is fine; for a table where clearing is meaningful, it is not. `backend/store/merge_crud.py :: update_merge_job_status` deliberately does *not* COALESCE `error_message` and `result_path`, precisely because clearing a stale error on a retry is a real requirement.

Second, `cached_at` is the one field assigned unconditionally: `cached_at = excluded.cached_at`. The TTL is therefore per-row, not per-column. Writing one fresh column resets the 6-hour clock for every other column in that row, including columns that were already hours old — so a row can be reported as a cache hit while some of its payload is older than the TTL nominally allows.

Third, and sharpest in practice: a row existing is not the same as a row holding what a given reader needs. From 2026-09-13 to 2026-09-24, the aggregation tab's availability map was written here with `preps_json`/`artifacts_json` as `None`, often as the *first* writer for a study whose modal had never been opened. `backend/routes/study_routes.py` and `backend/routes/project_routes.py` branched on `if cached:`, so they read that row as a full hit, `json.loads(None or "[]")` gave `[]`, and `study_routes.py` then persisted the `"[]"` back via COALESCE. Fixed in TKT-086: the map has its own table ([`study_sample_files_cache`](#table-study_sample_files_cache)), and both readers (since moved to `backend/helpers/study_detail.py` and `backend/helpers/workspace_studies.py`) now key on the column, treating `NULL` **and** `"[]"` as a miss (a public study always has a prep), which also heals rows poisoned before the fix. Any reader added against this table must check its own column, not row truthiness; `merge_helpers.py`, `qiita_fetch.py` and `llm_helpers.py` already do.

---

## See also

- [`03-data-access-and-caching.md`](03-data-access-and-caching.md) — how `study_detail_cache` and `biom_sample_cache` sit within the wider cache stack, alongside the in-process TTL memoization in `qiita_fetch.py`.
- [`02-authentication.md`](02-authentication.md) — both logins (classic Qiita and qiita-miint), one account per email and the `users` migration, the `auth_sessions` lifecycle and the classic re-check, session cookie handling, and the brute-force limits.
- [`07-merge-and-biom.md`](07-merge-and-biom.md) — the merge workspace/job model and BIOM artifact handling built on `merge_workspaces`, `merge_workspace_studies`, `merge_jobs`, and `biom_sample_cache`.
