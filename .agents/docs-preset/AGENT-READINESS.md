# Agent User Doc Preset — documentation assessment

## Assessment metadata

`date`: 2026-12-29
`method`: content-8.v2
`schema`: docs-preset.agent-readiness.v1
`revision`: Working tree based on `4a5c8a9` with the 0.3.0 documentation and skills.
`scope`: Normal review of the English README installation, first-use and scan instructions. Checked Markdown source, linearized table rows, local links, skill files, templates, requirements and changelog. Excludes this report and runtime agent behavior.

## Results

`coverage`: 17 verified observations, one unverified question, zero inapplicable. First baseline for this sample.
`score`: 87.5/100 (15 passed, 2 gaps), averaging the eight percentages equally.
`discoverability`: 1/2
`clarity`: 3/3 including one statement ambiguity check.
`context_independence`: 2/2
`completeness`: 2/2
`actionability`: 1/2
`representation_resilience`: 2/2
`accuracy_consistency`: 2/2
`decision_support`: 2/2

## Findings

### D2 — Finding the source folders
`evidence`: README → Install names both directories as inline code. A reader looking for the folders to copy must navigate the repository manually.
`fix`: Link each source directory from Install.
`verify`: Follow both links from the rendered README and check that each opens the directory containing its own SKILL.md.

### A2 — Verifying installation
`evidence`: Install asks the agent to report paths. It gives no way to tell whether the host recognizes the copied skills.
`fix`: Add a host-independent check: confirm the installed names appear in the host's skill list and request a read-only preview with one installed skill.
`verify`: A reader can distinguish files copied successfully from skills available for use.

## Unverified claims

`U1`: Discovery by any particular agent host requires a named host, version and installation test. No host was tested. A2 concerns the missing verification instructions.

## Evaluation sample

All targets are in README.md unless another file is named.

`D1`: Pass — Follow the report template and audit reference links; both resolve to the named local Markdown files.
`D2`: Gap — Reach each source directory directly from Install. Both paths are plain code.
`C1`: Pass — First use distinguishes review without edits from a request to update contracts.
`C2`: Pass — The two skill descriptions distinguish discovery of local conventions from editing with those conventions.
`C3`: Pass — “at most **8 sampled files, 2,000 characters per file**” under the large-repo heading. Can two files each contribute 1,500 characters, or must the second stop after 500? “Per file” permits both excerpts. Scan Guardrails confirms that excerpts from one file share its allowance.
`X1`: Pass — Install in isolation identifies both sources, their supporting files and an example destination.
`X2`: Pass — What gets written in isolation identifies the contract directory and the separate root guide.
`P1`: Pass — Trace the copy instructions through both source trees. Each contains SKILL.md and its references; the scanner also contains templates.
`P2`: Pass — Identify the five default outputs and what happens to an existing root guide from What gets written.
`A1`: Pass — First use gives a concrete scan preview prompt and an observable result: proposed writes.
`A2`: Gap — Install gives no test of recognition after copying.
`R1`: Pass — Reading First use rows without column dividers retains the task immediately before its prompt.
`R2`: Pass — Reading the contract table in source order retains each filename beside its purpose.
`F1`: Pass — The five contract names match the five contract templates; AGENTS.md is separate.
`F2`: Pass — The README's read-only review rule agrees with REQUIREMENTS.md and maintain-user-docs/SKILL.md.
`S1`: Pass — Install explicitly permits installing either skill individually.
`S2`: Pass — The large-repo section distinguishes representative sampling from a structural pass and explains when scores are omitted.
