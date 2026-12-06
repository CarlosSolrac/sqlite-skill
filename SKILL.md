---
name: sqlite
description: "Query and maintain local SQLite .db files safely with the sqlite3 CLI or Python's sqlite3 module. Use for: sqlite, .db file, EXPLAIN QUERY PLAN, slow query, index, "database is locked", SQLITE_BUSY, WAL, foreign_keys, STRICT, VACUUM INTO, backup, integrity_check. Also lists DuckDB as an option for analytics/CSV/Parquet work."
---

# SQLite (local files)

Scope: local `.db` files via the `sqlite3` CLI and Python's `sqlite3` module.
Not covered: managed/edge hosts (D1, Turso), other language drivers.

## Local tooling (this machine)

| Item | Value (verified 2026-12-06) |
|---|---|
| CLI | `sqlite3` 3.54.1, `C:\Users\carlo\AppData\Local\Microsoft\WinGet\Links\sqlite3.exe`, on PATH |
| Python | stdlib `sqlite3`, bundled SQLite 3.50.4 (not the CLI's 3.54.1); run scripts that touch untrusted files with `python -I` |
| DuckDB | CLI v2.0.1 at `C:\Users\carlo\AppData\Local\Microsoft\WinGet\Links\duckdb.exe`; Python module not installed (see Alternatives) |

- Quote SQL as one argument: `sqlite3 db.db "SELECT 1;"`. PowerShell and Git Bash treat `"`, `'`, `$` and backticks differently; prefer a heredoc (Bash) or a here-string (PowerShell) for multi-line SQL.
- CLI errors name the argument number, not the line, and the count includes options and the file name: `Error in 3rd command line argument: ...`.

## Safety defaults

1. **Read first, read-only.** Inspect with `sqlite3 -readonly db.db "..."`. In Python: `sqlite3.connect("file:db.db?mode=ro", uri=True)`. Both reject writes with `attempt to write a readonly database` (verified).
2. **Back up before any write.** `sqlite3 db.db "VACUUM INTO 'backup.db';"` or `sqlite3 db.db ".backup backup.db"` (both verified). Never `cp` a live database: the copy can be torn, and with WAL the `-wal` file's uncheckpointed commits are left out. To guard a read-write connection, `PRAGMA query_only=ON` also rejects writes (verified).
3. **Ask before schema changes or migrations** (matches the global CLAUDE.md rule).
4. **Bound parameters only.** Python: `conn.execute("... WHERE id = ?", (x,))`. Never build SQL with f-strings or shell interpolation. Identifiers cannot be bound: whitelist them.

## Silent-bug checklist

| Trap | Fact | Fix |
|---|---|---|
| Foreign keys do nothing | `PRAGMA foreign_keys` is OFF by default, per connection (Python default confirmed `0`) | `PRAGMA foreign_keys = ON` on every connection |
| Declared type is not enforced | Plain `INTEGER` column stored `'abc'` as text (verified) | `STRICT` tables: same insert fails with `cannot store TEXT value in INTEGER column` (verified) |
| `STRICT` is not all-or-nothing | A number inserted into a `STRICT` TEXT column is stored as text, not rejected (verified) | Validate in the application. A `CHECK (typeof(t)='text')` does not catch it: the value is already converted before the check runs (verified). Only a check on the content, such as a `GLOB` pattern, can |
| `ALTER TABLE` limits | Add/rename are fine; drop/retype/constraint changes need a table rebuild | Treat as a migration: ask first |

## Concurrency

| Symptom | Cause | Fix |
|---|---|---|
| `database is locked` (`SQLITE_BUSY`) | Another connection holds the lock | `PRAGMA busy_timeout = 5000` (per connection; the CLI default is 0, Python's `connect()` already sets 5000); keep write transactions short |
| `database table is locked` (`SQLITE_LOCKED`) | Conflict inside one connection | Fix the code path; a blind retry loop won't clear it |
| `database is locked` (`SQLITE_BUSY_SNAPSHOT`) after `BEGIN`, a read, then a write | Deferred read-to-write upgrade on a stale snapshot (reproduced); `busy_timeout` does not help | Roll back and retry the whole transaction, or `BEGIN IMMEDIATE` up front for any transaction that will write |
| Readers blocked by a writer | Rollback-journal mode | `PRAGMA journal_mode = WAL` (persistent) |
| Large `-wal` file | Long-lived reader blocks checkpoints | Close readers; `PRAGMA wal_checkpoint(TRUNCATE)` |

## Performance

1. **`EXPLAIN QUERY PLAN` first** (cheap, read-only): `sqlite3 db.db "EXPLAIN QUERY PLAN SELECT ..."`.
2. Reading the plan:
   - `SEARCH ... USING INDEX` / `COVERING INDEX`: good.
   - `SCAN ... USING COVERING INDEX`: a full pass over narrow index entries, often fine.
   - `SCAN t`: full table scan, fix unless the table is tiny.
   - `USE TEMP B-TREE FOR ORDER BY`: sort cost.
3. Index shapes:

| Predicate | Index |
|---|---|
| `a = ? AND b = ?` | composite index on `(a, b)`, columns tested with `=` leading |
| `a = ? ORDER BY b` | composite `(a, b)`, which also removes the sort step |
| `col LIKE 'x%'` | column and index declared `COLLATE NOCASE`, or `PRAGMA case_sensitive_like=ON` with a plain index, or `GLOB 'x*'` for case-sensitive matching. A plain index with default `LIKE` still shows `SCAN` (verified) |
| `col LIKE '%x%'` | an index cannot seek on a leading wildcard: use a covering-index scan, or FTS5 with the trigram tokenizer |
| `lower(col) = ?`, `json_extract(...) = ?` | expression index, or generated column plus index |
| small slice of rows (`status='open'`) | partial index |

4. **Measure properly.** Time with `.timer on` (engine time), not a shell stopwatch. Report rows scanned alongside latency. Repeat 10+ times and report the median and range, since cold first runs skew results.
5. Indexes slow writes, so add them deliberately. Name only the columns you need: `SELECT *` rules out covering indexes. `VACUUM` rewrites the whole file and is not a tuning tool.
6. `sqlite_stat1` is empty until `ANALYZE` runs, so plans can differ after it. A tiny table may show `SCAN` regardless.

## Python module notes

- `executemany` inside one transaction, not a commit per row.
- In-memory DB (`":memory:"`) for tests; set `PRAGMA foreign_keys = ON` in the fixture.
- Integrity: `PRAGMA quick_check;` (fast), `PRAGMA integrity_check;` (full, slow on big files). `PRAGMA optimize;` before closing a long-lived connection.

## Alternatives: DuckDB (option, CLI installed)

Consider DuckDB instead of SQLite when the work is **analytical** rather than transactional:

| Need | Better fit |
|---|---|
| Aggregations/joins over large tables, columnar scans | DuckDB |
| Query CSV or Parquet files directly, no import step | DuckDB |
| Many small writes, multi-connection app storage, embedded app DB | SQLite |
| Single portable file others will open with `sqlite3` | SQLite |

- DuckDB can read SQLite files through its `sqlite` extension. Verified read-only: `duckdb -c "ATTACH 't.db' AS s (TYPE sqlite, READ_ONLY); SELECT * FROM s.p;"`. If a column holds values that contradict its declared type, the attach fails with `Mismatch Type`; `SET sqlite_all_varchar=true;` before the `ATTACH` loads everything as text (verified).
- For DuckDB SQL or Python, use the installed `duckdb-dialect:duckdb-sql` and `duckdb-dialect:duckdb-python` skills; they cover DuckDB 2.0 syntax changes.
- The Python `duckdb` module is **not** installed (CLI only). Installing it adds a dependency (`pip install duckdb`): **ask first**.

## Attribution

The silent-bug checklist, concurrency table, index-shape table and measurement guidance are adapted from the `sqlite-ops` skill (front matter: `license: MIT`, `author: claude-mods`; local copy `sqlite3-SKILL.md`). Several rows follow its structure closely. Upstream: https://github.com/0xDarkMatter/claude-mods/blob/main/skills/sqlite-ops/SKILL.md

Copyright (c) 2025-2026 0xDarkMatter (from the repository's LICENSE file).

MIT permission notice (applies to the adapted portions): permission is granted, free of charge, to use, copy, modify, merge, publish, distribute, sublicense and sell copies of the material, provided the copyright notice and this permission notice are included in all copies or substantial portions. The material is provided "as is", without warranty of any kind.

Commands marked "verified" were run on this machine on 2026-12-06 against the `sqlite3` 3.54.1 CLI, Python's bundled SQLite 3.50.4 (Python checks) and the DuckDB 2.0.1 CLI.
