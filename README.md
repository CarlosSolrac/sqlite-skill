# sqlite skill

A lean Claude Code skill for querying and maintaining local SQLite `.db` files with the `sqlite3` CLI or Python's `sqlite3` module. It also lists DuckDB as an option for analytical work. The skill itself is `SKILL.md`; this README is for humans and is not loaded by Claude.

## Install

Copy this folder (or just `SKILL.md`) to `~/.claude/skills/sqlite/`.

## Scope

- In: local `.db` files, `sqlite3` CLI, Python `sqlite3`, DuckDB as an alternative.
- Out: managed/edge hosts (D1, Turso), other language drivers.
- Machine-specific: the tooling table in `SKILL.md` lists this machine's WinGet install paths and versions. Update it on another machine.

## Verification log (2026-12-06, Windows 11)

Run against `sqlite3` 3.54.1, Python's bundled SQLite 3.50.4 (Python checks, `python -I`) and the DuckDB 2.0.1 CLI, using throwaway databases:

- `-readonly` and Python `mode=ro` reject writes; `PRAGMA query_only=ON` does too.
- `VACUUM INTO` and `.backup` produce usable copies; `.timer on` and `-json` work.
- `foreign_keys` defaults to 0 in Python. Python's `connect()` sets `busy_timeout` to 5000; the CLI default is 0.
- Plain `INTEGER` column stores `'abc'` as text; `STRICT` rejects it. A number in a `STRICT` TEXT column is stored as text, and a `typeof()` CHECK does not catch it.
- A plain index with default `LIKE 'x%'` shows `SCAN`; `COLLATE NOCASE` index, `case_sensitive_like=ON` and `GLOB` show `SEARCH`.
- Deferred read-then-write upgrade on a stale WAL snapshot fails with `SQLITE_BUSY_SNAPSHOT`.
- DuckDB `ATTACH ... (TYPE sqlite, READ_ONLY)` reads a SQLite file and refuses writes; a mixed-type column fails with `Mismatch Type` unless `SET sqlite_all_varchar=true`.

Not verified: covering-index plans on realistic table sizes (test tables were tiny), and the YAML front matter was checked by eye (no YAML parser installed).

## Review history

- Source evaluation: five candidates were reviewed. Only `sqlite-ops` added anything; the others were excluded (a persona-override agent prompt with no technical content, Rust/Tauri boilerplate, and a recipe list with unsafe backup and SQL-building tips).
- A Codex review stalled with no output and was cancelled. An Opus review followed; its findings were reproduced before being applied (LIKE/index row, STRICT CHECK advice, BUSY/LOCKED wording, attribution wording).

## Attribution and licence

The silent-bug checklist, concurrency table, index-shape table and measurement guidance in `SKILL.md` are adapted from the `sqlite-ops` skill by 0xDarkMatter (`claude-mods`). Several rows follow its structure closely. `SKILL.md` itself carries no attribution; keep this notice with any copy you distribute.

Upstream: https://github.com/0xDarkMatter/claude-mods/blob/main/skills/sqlite-ops/SKILL.md

Copyright (c) 2025-2026 0xDarkMatter

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
