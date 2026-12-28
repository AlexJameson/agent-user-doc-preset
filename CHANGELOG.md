# Changelog

## 0.2.0

- Every scan assesses agent readiness and proposes five default files. An approved update registers missing contracts and preserves local extensions.
- Readiness reports separate metadata, results, findings, unverified claims and the evaluation sample. Successful examples stay with their check IDs and pass conditions.
- `content-8.v2` reports evidence across eight equally weighted dimensions and tests individual statements for ambiguity. Structural scans record limits without scoring.
- Start a new baseline when migrating from six factors or `content-8.v1`. Keep earlier assessments separate when comparing results.
- Standalone reviews remain read-only. Both skill folders include the same assessment guide and work independently.
- The preset now ships only the two portable skills. The optional OpenCode agent definition and command wrappers have been removed.
- To upgrade, replace both installed skill directories and run `scan-user-docs` to update the default contracts. Existing Markdown-KV schemas remain at v1.

## [0.1.2](https://github.com/AlexJameson/agent-user-doc-preset/releases/tag/v0.1.2) — 2026-08-17

- Added three scan modes: `normal`, `bounded`, and `control-plane-only`. The scanner first inspects the repository layout and uses available `llms.txt` and `llms-full.txt` indexes as discovery aids.
- Simplified contract templates and clarified how the maintenance skill and optional documentation writer use the scanner's findings.
- Updated the repository name from `agent-users-doc-preset` to `agent-user-doc-preset`. Published ZIP and tar.gz archives with SHA-256 checksums.

## [0.1.1](https://github.com/AlexJameson/agent-user-doc-preset/releases/tag/v0.1.1) — 2026-08-17

- First tagged release. `scan-user-docs` generated four Markdown contracts for the manifest, tooling, style, and structure, and linked them from `AGENTS.md`.
- `maintain-user-docs` supported writing, editing, reviewing, and restructuring documentation with English and Russian writing guidance.
- Included an optional documentation writer and OpenCode commands for scanning and reviewing documentation. Published a ZIP archive and checksum.
