# Decisions

Append-only, newest first. Features added, changed, rejected or removed, pivots and design choices. Read this before proposing a feature. To reverse a decision, add a new entry; don't edit the old one.

## 2026-12-29: Keep release-only repo minimal (no `scripts/` boilerplate)
- **Status:** added
- **Context:** During the cleanup and tech-debt pass ([prompt log](prompts/2026-12-29_codebase-cleanup-tech-debt.md)), this repo had only `README.md`, `AGENTS.md`, and `TODO.md` — no source code, build, or test suite.
- **Options considered:**
  1. Copy full template scaffolding (`scripts/check-*.sh`, `scripts/push.sh`, `.github/`) into this repo.
  2. Add only the required tracking and safety files (`.gitignore`, `CLAUDE.md`, `GEMINI.md`, `CHANGELOG.md`, `docs/decisions.md`, `docs/prompts/`), and run the workflow's check scripts externally.
- **Decision:** Option 2 — keep this public APK-download repo minimal.
- **Why:** Fewer files to maintain in a repo that exists solely to publish GitHub Release downloads; `check-tracking.sh`, `check-branch-name.sh`, and `check-large-files.sh` from `agents-workflow` still verify it cleanly.
- **Revisit when:** Source code, release-automation scripts, or CI/checks are added to this repository.
