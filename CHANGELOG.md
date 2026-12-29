# Changelog

Newest first. Headings: Added, Changed, Fixed, Hotfix, Removed. Rejected ideas go in `docs/decisions.md`.

## 2026-12-29
### Added
- `.gitignore` covering secrets, OS junk, media, and Android binaries (`*.apk`, `*.aab`).
- Project memory and agent files: `CLAUDE.md`, `GEMINI.md`, `docs/decisions.md`, `docs/prompts/README.md`, and the prompt log for this cleanup pass.

### Changed
- Updated `AGENTS.md` to document that this is a public APK-download repository with no source code or binaries in git.
- Clarified `README.md` wording to state that APKs live on GitHub Releases rather than in git; verified all download and site links return HTTP 200.
- Completed and moved the codebase cleanup task to `## Done` in `TODO.md`.
