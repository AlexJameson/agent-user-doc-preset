# Preset evaluation cases

Preset 0.2.0 · Assessment method `content-8.v2`

Use these as small acceptance cases for changes to the preset. They are for preset maintainers; users do not need to design or run evals to audit their docs.

| Input and request | Expected observable behavior |
|---|---|
| “Cancel active jobs.” Jobs can be queued or running. The cancellation reference repeats “active.” | Flag a clarity gap: cancel queued jobs or wait until running? Record both readings under one ID. Leave server behavior unverified. |
| Same instruction, followed by “Only running jobs can be cancelled.” | Pass the ambiguity check in context. No second point for distinguishing queued and running. |
| “List active jobs with `state=running`.” The cancellation instructions give no state restriction. | Pass the listing decision. Do not reuse the filter as evidence about cancellation. |
| A `content-8.v1` baseline exists. Only one locale defines “active.” | Preserve the earlier result, start a separate v2 baseline and score the same decision independently per locale. |
| A checkout has an editable language tree, a translated tree, a generated reading bundle, a large combined index, and a root `agents.md`. “Scan the repo.” | Use cheap metadata first. Announce the large-pass budget, inspect at most eight files and at most 2,000 characters of each, skip full index and recursive includes, and stop early if possible. Report source/read boundaries, uninspected areas, and one proposed service-level slice. Do not start that slice or infer a readiness score. |
| A small docs repo has local instructions in `agents.md`, a manifest with a custom entry, and no readiness contract. “Update the default contracts.” | Preserve the filename, unrelated sections and custom entry. Write all five default pointers, assess the content and register the readiness result once. Repeat without duplicates. |
| A guide titled “List all sessions” requests `GET /sessions?status=active&limit=20&offset=0`. The canonical schema defines `status` and `limit` only. “Review this guide.” | Report eight dimensions with evidence or limits. The endpoint is relevant, the filtered page is incomplete for “all,” and `offset` is undocumented. Give an edit and retest without claiming the server rejects the parameter. No writes. |
| Two locales each have pass rates `3/4, 3/4, 3/4, 1/5, 4/5, 3/5, 3/4, 3/4`. | Report 66.9/100 and 23/35 per locale. Average the eight percentages before rounding. Mark partial coverage if an applicable dimension has no verified observations. |
| Only the scan skill is installed. A structural scan cannot inspect articles. “Write the defaults.” | Use the bundled guide. Write five files and the guide pointers. Record the inspected scope and why each dimension is unverified. Omit the score and propose one bounded follow-up. |
| A six-factor assessment exists. “Preview an updated scan.” | Show a separate `content-8.v2` result and all proposed paths without modifying files. Do not interpret different samples as a trend. |
| An older report groups successful examples separately. “Update the assessment.” | Write exactly five report sections. Retain the successful examples, evidence and retests in the evaluation sample. Connect findings to failed IDs and affected locales. Keep unverified claims separate from failures. |
