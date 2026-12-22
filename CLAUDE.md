# claude-memo ("Memo")

Open-source (MIT, public repo `sergei-aronsen/claude-memo`) memory system for Claude Code: an Obsidian vault of Zettelkasten notes, a SQLite FTS5 + embedding index, hooks for automatic capture, a `/memo` skill and an optional MCP server. The folder is named `trendradar` but the project is claude-memo; it has no relation to TrendRadar. No server, no deploy: users `git clone` it to `~/.claude/skills/memo-skill`. Package version is 1.0.0 (`pyproject.toml`); changes go in `CHANGELOG.md` under `[Unreleased]`.

## Because the repo is public
- Never commit personal data, API keys, real vault contents or project-specific names. Check before every push.
- This file is tracked and public: keep it free of private paths and account details.
- `.gitignore` lists `.claude/` and `.planning/`, but `.planning/` (old GSD planning notes) is still tracked. Do not extend it; it is history, not instructions.

## Stack
Python >=3.11 (CI runs 3.11 and 3.12), `sentence-transformers` with `intfloat/multilingual-e5-large` (1024 dims, local), numpy, PyYAML; optional `mcp[cli]` for the MCP server. `uv` is only the dev toolchain (`uv.lock`, `package = false`): the project is a script bundle, not a built package. Local env: `.venv` in the repo root.

## Commands
Run from the repo root. These are the same checks CI runs:
```
pip install -r requirements.txt
pip install ruff mypy types-PyYAML bandit pytest pytest-cov
ruff check scripts/ tests/ && ruff format --check scripts/ tests/
mypy scripts/
bandit -r scripts/ -ll
pytest tests/ --cov=scripts        # tests stub sentence_transformers; "-m slow" opts into the real model
pip-audit -r requirements.txt
```
Manual run against a throwaway vault: `bash scripts/init_vault.sh /tmp/test-vault`, then `python3 scripts/memo_engine.py search "query" --vault /tmp/test-vault`. First real use downloads the model (~1.1 GB) via `memo_engine.py warm-up`.

## CI and release
`.github/workflows/ci.yml` runs on push to `main` and on PRs, only when `scripts/**`, `tests/**`, `requirements.txt`, `pyproject.toml`, `uv.lock` or the workflow change. It installs CPU-only torch first (the default wheel pulls ~3 GB of CUDA), then lint, format, mypy, bandit, pytest, plus a parallel `pip-audit` job. Actions are pinned to full SHAs; keep it that way. Dependabot opens one monthly PR for all ecosystems. Releases are manual: CHANGELOG plus git tag.

## Layout
- `scripts/memo_engine.py` is the core (vault, index, search, dedup, decay, supersede); `memo_utils.py` holds shared helpers and the locking writer; `memo_mcp_server.py` is the MCP server.
- Hooks (wired from `examples/hooks.json`): `session_context.py` (SessionStart), `auto_memo_hook.sh` -> `save_raw_log.py` + `auto_memo.py` (SessionEnd), `pre_compact_save.py` (PreCompact), `should_suggest_memo.py` (Stop). `compile_logs.py` and `setup_automation.sh` are the cron side.
- `SKILL.md` is the skill Claude loads at runtime (long, user-facing instructions for `/memo`). `README.md` is the user doc. `references/` and `docs/superpowers/specs/` hold design notes.

## Invariants
- The vault (markdown) is the source of truth; the index is derived and rebuildable. The index lives outside the vault in `~/.cache/memo/<sha256(realpath(vault))>/`, not in `<vault>/.memo/`.
- All writes go through the flocked save path (`save_memo_and_index`); never write notes or the index directly, and never take a shared lock that can deadlock itself.
- The index records the embedding model and `EMBEDDING_SCHEMA_VERSION` in `index_meta.json`. Changing the model or vector schema means bumping the version; search and save then demand `reindex --full`.
- Hooks must be fast and must never break a Claude Code session: SessionEnd stage 1 makes no API call, stage 2 runs detached. A SessionEnd with a missing or <2048-byte transcript is a subagent and is skipped (the same threshold is duplicated in `auto_memo_hook.sh`, `auto_memo.py`, `save_raw_log.py` and `pre_compact_save.py`; change all four).
- Anything sent to an LLM goes through `privacy.py` redaction, over https only. Deliberate difference from the global rule: LLM API calls send the identified UA `claude-memo/1.0 (+repo URL)`, not a browser UA (public tool, provider APIs only). Keep it identified, never the library default.
- Config comes from env: `MEMO_VAULT_PATH` (vault), `ANTHROPIC_API_KEY` or `MEMO_API_KEY` (optional, only for auto-capture and `query`). Never print or log keys.
- Auto-forget (`decay`) only archives and is dry-run unless `--apply`; supersede marks older notes, never deletes.
