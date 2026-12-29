# buildops-releases: guide for AI agents

Shared rules: [kadeep47/agents-workflow](https://github.com/kadeep47/agents-workflow) `AGENTS.md`. This file adds what is specific to this repo and wins on conflicts.

## What this repo is

Public release-download repository for **BuildOps for Android**. It contains no source code, build configuration, or test suite. APKs are published as GitHub Release assets — do not commit `.apk`, `.aab`, or other binaries over 5 MB to git.

## Public repo rules

- Never commit secrets, `.env` files, personal/private data, or internal notes.
- Project memory lives in `CHANGELOG.md`, `docs/decisions.md`, and `docs/prompts/` (redacted for public visibility).

## TODO

`TODO.md` tracks this repo's feature and implementation work. Check it before starting work, and keep it current: every entry says why it is needed, when it is needed, and its timeline.
