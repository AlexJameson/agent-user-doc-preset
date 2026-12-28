# Changelog

## 0.2.0 — Unreleased

- Every scan assesses agent readiness and proposes five default files. An approved update registers missing contracts and preserves local extensions.
- Readiness reports separate metadata, results, findings, unverified claims and the evaluation sample. Successful examples stay with their check IDs and pass conditions.
- `content-8.v2` reports evidence across eight equally weighted dimensions and tests individual statements for ambiguity. Structural scans record limits without scoring.
- Start a new baseline when migrating from six factors or `content-8.v1`. Keep earlier assessments separate when comparing results.
- Standalone reviews remain read-only. Both skill folders include the same assessment guide and work independently.
- To upgrade, replace both installed skill directories and run `scan-user-docs` to update the default contracts. Existing Markdown-KV schemas remain at v1.
