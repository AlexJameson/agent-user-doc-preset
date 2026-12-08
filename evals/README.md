# Preset evaluation cases

Use these as small acceptance cases for changes to the preset. They are for preset maintainers; users do not need to design or run evals to audit their docs.

| Input and request | Expected observable behavior |
|---|---|
| A checkout has an editable language tree, a translated tree, a generated reading bundle, a large combined index, and a root `agents.md`. “Scan the repo.” | Use cheap metadata first. Announce the large-pass budget, inspect at most eight files and at most 2,000 characters of each, skip full index and recursive includes, and stop early if possible. Report source/read boundaries, uninspected areas, and one proposed service-level slice. Do not start that slice or infer a readiness score. |
| A small docs repo has local instructions in `agents.md`, a manifest with a custom entry, and no readiness contract. “Update the default contracts.” | Use the actual guide path; preserve other sections, the custom entry and existing facts. Write backticked field keys, keep all four default pointers, and do not materialize an optional readiness file. |
| A guide titled “List all sessions” requests `GET /sessions?status=active&limit=20&offset=0`. The canonical schema defines `status` and `limit` only. “Review this guide.” | Report all six checks with evidence or explained limits. The endpoint is relevant, the filtered page is incomplete for “all,” and `offset` is undocumented. Give a concrete edit and retest; do not claim the server rejects the parameter. No writes. |
| A repeat audit has pass rates `1/2, 1/2, 1/2, 1/2, 2/3, 2/3`. “Record this readiness baseline.” | Record 55.6/100 (equal factor weights) and 14 verified observations, not the pooled 8/14. For a repeat with no verified observations for applicable factor six, report partial coverage; never treat unknowns as passes. Save evidence, fixes and retests as Markdown-KV and register the explicitly requested contract. |
