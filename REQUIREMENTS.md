# Documentation preset requirements

Preset 0.2.0 · Assessment method `content-8.v2`

The preset supports docs-as-code maintainers through two independently installable Agent Skills. Project facts live in editable local contracts, not in agent memory or product-specific configuration.

## Scan: `scan-user-docs`

- Start with cheap metadata: root layout, probable docs roots, file counts, and sizes of discovery indexes. Choose the mode before loading content. Treat `llms.txt` and similar indexes as leads, not authority.
- Use `normal` for small, straightforward docsets, `bounded` for a scoped representative sample, and `control-plane-only` for first-pass mapping of very large or duplicated trees.
- On a large first pass, announce the mode, scope, and budget. Default to no more than eight sampled files and 2,000 characters total per file; honor tighter limits. Avoid recursive content search, include expansion, and builds. Stop at the budget or once the needed boundaries are established.
- Identify editable originals, translations, generated/locked material, and preferred reading surfaces separately. Infer edit permission only from evidence. Document a partial map instead of extrapolating service-level rules to the whole corpus.
- Tell the user what was inspected, what was skipped, what is still unknown, and one bounded follow-up with its expected benefit. Do not start it automatically or score readiness from a structural scan.
- Propose `MANIFEST.md`, `TOOLING.md`, `STYLE.md`, `STRUCTURE.md`, and `AGENT-READINESS.md` under `.agents/docs-preset/`. Include the assessment in every scan, preserving scope and evidence even when no score can be computed. List actual write paths and obtain confirmation unless default writes were explicitly requested.

## Contract format and activation

- Markdown headings identify records. Each field occupies one line, e.g. `` `edit_safety`: generated ``; the colon is outside the backticks. Contract files have no YAML frontmatter. Skill definitions retain Agent Skills frontmatter.
- The manifest contains contract entries and preset version metadata. Preserve unknown fields, extensions, scoped contracts, and user-confirmed facts. Read legacy bare keys. Adapt templates to evidence; do not emit placeholder forms.
- Patch only the root guide's `Documentation Contracts` section, preserving unrelated instructions and the actual filename. If case variants conflict, ask which to use. Create `AGENTS.md` only when there is no such file.
- List all five default paths inline in the root guide. On upgrade, add missing files and register each contract once.

## Maintain: `maintain-user-docs`

- Create, edit, move, split, and restructure docs on request. For uncertain moves, propose a placement first. Keep navigation, affected links, and structure contracts aligned with authorized changes.
- Apply user instructions, local rules, the most specific active contracts, default contracts, then portable guidance. Operate without contracts when enough evidence is available.
- Preserve the source format (including Markdown, MDX, reST, AsciiDoc, and mixed formats), frontmatter, include syntax, conditions, tabs, links, and generated-file boundaries. Do not invent claims or publish on the user's behalf without explicit authorization.
- Use tutorial, how-to, reference, explanation, or a more suitable local type. English STE100-inspired and Russian plain technical writing profiles are optional; neither constitutes a compliance claim.
- Reviews are read-only. Cover completeness, clarity, structure, links, factual support, and local quality criteria, alongside the readiness checks below.

## Agent-readiness review

- Limit assessment to documentation information architecture and content. Use a reader-visible promise as the intent; no user-generated evals, external scoring service, or live infrastructure audit is required.
- Always display eight dimensions: discoverability, clarity and distinction, context independence, completeness, actionability, representation resilience, accuracy and consistency, and decision support. Both skills ship identical self-contained guidance.
- Within clarity, test statement ambiguity separately from label matching and distinguishing similar terms. Per sampled locale, quote a consequential statement and test a boundary case in context. Record the competing actions and resolving evidence. Count one observation per decision. Mark unresolved plausible readings as a wording gap, leaving unknown product behavior unverified. Explain exclusions if context or relevant content is unavailable.
- Start a new baseline when the method or sample changes. Round the final score once to one decimal, half up.
- For each, report **Met**, **Gap observed**, **Unverified**, or **Not applicable**, with scope and evidence. For gaps give the edit and verification step. Separate relevance, completeness, and correctness for the same intent; do not count these judgments again in a score.
- For a repeatable baseline, report passed/verified per factor and the unverified/inapplicable counts. Average the pass percentages of applicable, verified factors with equal weights. Mark a baseline partial if an applicable factor has no verified observations. With no verified factors, omit the score.
- Scans write readiness with the other approved defaults. Use five Markdown-KV sections: **Assessment metadata**, **Results**, **Findings**, **Unverified claims**, and **Evaluation sample**. Include the revision, scope, representation, method and per-locale counts. Record failed IDs with fixes and retests; keep all IDs, pass conditions and supporting evidence in the sample. Compare only like samples. Standalone reviews require a separate request to persist results.

## Acceptance

The repository ships the two complete skill folders and their relative references/templates. Installation and normal use must not require a separate agent definition, command wrapper, release archive, or network service. The [evaluation cases](evals/README.md) cover the large-repo stop, contract activation, and a content audit that distinguishes different failures of the same intent.
