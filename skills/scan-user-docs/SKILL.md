---
name: scan-user-docs
description: >-
  Use when docs-preset contracts are missing, stale, contradicted, or when the
  user asks to scan docs. Detects docs tooling, user-facing surfaces, style, and
  structure, assesses readiness, then writes Markdown-KV contracts and updates AGENTS.md.
metadata:
  version: "0.3.0"
---

# Scan User Docs

This skill creates or updates the required default contract set in
`.agents/docs-preset/`:

- `MANIFEST.md`
- `TOOLING.md`
- `STYLE.md`
- `STRUCTURE.md`
- `AGENT-READINESS.md`

It also creates or updates a root `AGENTS.md` section that lists all five
contract paths inline for downstream agents.

Every scan reports readiness. Use the bundled `references/agent-readiness.md`
within the scan budget. Include the assessment in the same proposed write as
the other contracts. No separate audit request or second skill is required.

`MANIFEST.md` is mandatory for every contract write/update. Create it from
`templates/MANIFEST.md`. Use `templates/TOOLING.md`, `templates/STYLE.md`, and
`templates/STRUCTURE.md` and `templates/AGENT-READINESS.md` as shapes. Adapt
them to repo findings. Set `preset_version` to the skill version.
Create or patch `AGENTS.md` from `templates/AGENTS.md`.

Run on demand only. Do not run background scans or exhaustive audits.

Start with a cheap repo fingerprint before reading deeply. Do not treat the
context window as the scan budget. Use repo shape, docs roots, generated/source
splits, and cheap file-pattern counts to choose a scan mode.

## Workflow

1. Build a cheap fingerprint from top-level layout, obvious docs/config files, and cheap file-pattern counts.
2. Note the presence and size of discovery indexes such as `llms.txt` and `llms-full.txt` without loading them. Read a relevant excerpt only within the selected budget; verify important claims against local sources.
3. Classify the repo type and choose a scan mode.
4. Detect cheap, high-confidence facts within that scan mode.
5. Classify each fact as `detected`, `inferred`, `user`, or `unknown` when that distinction helps downstream work.
6. If `MANIFEST.md` exists, use active entries to discover contract files.
7. Prepare all five defaults even for an older installation. Register missing
   entries once. Assess all eight dimensions and report evidence and gaps.
   Reuse named observations for repeat scans, separating locales and methods.
   If a limited scan cannot repeat an existing baseline, retain that baseline
   with its scope and date and identify the current coverage separately.
8. Use the existing root agent guide with its actual filename, including `agents.md`. If multiple case variants exist, ask which to patch; never create a competing file.
9. Patch only its `Documentation Contracts` section. If no root agent guide exists, prepare `AGENTS.md` from the template.
10. Summarize findings in one compact message and list all files to write.
11. Write only after confirmation unless the user explicitly asked to write defaults.
12. After the write finishes, ask up to three maintainer questions in chat if the answers would materially improve future docs work. Do not write unanswered maintainer questions into contract files.

For empty or messy repos, ask at most three bootstrap questions: product/project,
primary reader, and first desired docs outcome.

## Scan Guardrails

Classify the repo before deeper reads. Useful repo types include:

- Code repo with light docs.
- Docs-first project with one primary docs root.
- Knowledge base or note vault.
- Large or enterprise multi-product docs repo.
- Source plus generated-docs mirror.

Choose one scan mode:

- `normal`: Use for small or medium repos with a few obvious docs roots. Reading dozens of files is acceptable when they are likely to change the contract.
- `bounded`: Use for structured repos with many docs files or several major subtrees. Sample representative files by subtree instead of reading broadly.
- `control-plane-only`: Use when scale or duplication makes page sampling across the repo impractical. Read root guidance, build/config files, and representative navigation markers only. A small project with one generated output directory can still use `normal`.

Escalate from `normal` to `bounded` or `control-plane-only` when cheap signals show that a full content scan would be wasteful. Signals include many docs-like files, multiple language roots, generated bundles, translation trees, many top-level docs roots, or obvious enterprise structure.

For large repos, write a partial contract on purpose. Capture edit boundaries, canonical surfaces, generated outputs, placement rules, and dominant structure. Do not attempt page inventory or exhaustive sampling.

**Large-repo first pass:** use directory names and aggregate file counts rather than dumping a file list. Before reading content, tell the user the mode, scope, and budget. Default to at most **8 sampled files and 2,000 characters per file** across excerpts; honor a smaller user budget. This is a sampling limit, not a token estimate. Read the applicable rules first. If you cannot establish an edit boundary within budget, leave it unknown rather than guessing or writing across it.

Start with root guidance, build/navigation config, and one representative subtree marker. Distinguish the editable source, translations, generated references, and the representation agents should read; do not sample copies as independent evidence. No recursive content search, include-tree expansion, or build on this pass. Stop when boundaries are known or the budget is spent, whichever comes first.

**Close the pass in chat:** name the files or roots inspected, what was skipped, and which conclusions are partial. Suggest one specific next iteration (for example, one service's navigation → one operation → its reference) and what it would establish. Wait for the user to request it. For a structural pass, record the actual boundaries, mark uninspected dimensions unverified with reasons, and omit the score. Never expand the budget to fill the report.

## Detect

- Source format: Markdown, MDX, reST, AsciiDoc, mixed, or unknown.
- Tooling/platform: MkDocs, Docusaurus, Zensical, Mintlify-style config, plain Markdown, custom static generator, mixed, or unknown.
- Repo type and scan mode.
- Docs root or user-facing surfaces.
- Navigation source: `llms.txt`, `llms-full.txt`, `mkdocs.yml`, `sidebars.*`, `zensical.toml`, README links, or unknown.
- Build, preview, and lint commands from README, package scripts, Makefile, pyproject, CI, or config.
- Generated/locked outputs: `site/`, `build/`, `dist/`, `_build/`, `.docusaurus/`, generated API refs, non-editable files.
- User-facing surfaces: `README.md`, `docs/`, examples, tutorials, changelog, release notes, API samples/reference, user-facing developer notes.
- Lightweight zones from nav labels and top-level docs directories.
- Style signals: language, tone, heading style, filename style, terminology, frontmatter, includes, admonitions, diagrams, code blocks.

Agent workflow files, OpenSpec, assistant commands, and agent config are not
user-facing documentation surfaces unless explicitly requested. You may read
local rules/agent files only as safety constraints.

## AGENTS.md Rules

- `AGENTS.md` is an activation aid, not a contract. Keep contract facts in `.agents/docs-preset/`.
- Preserve unrelated `AGENTS.md` content.
- If `AGENTS.md` exists, update only one dedicated section named `Documentation Contracts`.
- Use `templates/AGENTS.md` for a new guide only when no case variant exists.
- Keep the section pointer-only. Do not copy repo-specific tooling, style, structure, or review content into `AGENTS.md`.
- The section must list these exact paths inline:
  - `.agents/docs-preset/MANIFEST.md`
  - `.agents/docs-preset/TOOLING.md`
  - `.agents/docs-preset/STYLE.md`
  - `.agents/docs-preset/STRUCTURE.md`
  - `.agents/docs-preset/AGENT-READINESS.md`
- If existing local rules conflict with the proposed contract pointers, report the conflict rather than overwriting the rules.

## Contract Rules

- Contracts use Markdown headings for records and one field per line, e.g. `` `repository`: `README.md` — contributor guide. `` Backtick the key only; put the colon outside. Accept legacy bare keys when reading, without duplicating fields.
- Do not use YAML frontmatter.
- Keep fields lean. Do not add template-only metadata that does not affect edits, review, placement, or verification.
- Put generic review heuristics in `maintain-user-docs`, not in generated repo contracts.
- Put unresolved maintainer prompts in chat, not in generated contract files.
- Preserve unknown keys, extension records, and manifest entries.
- On re-run, update changed detected facts only.
- Ask before replacing user-confirmed facts.
- `MANIFEST.md` lists contract files only; never put style, tooling, or structure rules in it.

Validation message must explicitly list the five required default files and
the root guide by its actual filename when it will be created or updated:

```md
I will write these contracts:
- `.agents/docs-preset/MANIFEST.md`
- `.agents/docs-preset/TOOLING.md`
- `.agents/docs-preset/STYLE.md`
- `.agents/docs-preset/STRUCTURE.md`
- `.agents/docs-preset/AGENT-READINESS.md`

I will also create or update:
- `AGENTS.md`
```

## STYLE.md Output

Generate concrete decisions, not a form:

- Do not attach `prompt:` to detected, inferred, or user-confirmed records.
- Do not add placeholder `scoring`, `status`, `scope`, or similar fields unless they carry concrete repo-specific meaning.
- Prefer `source:` only when it materially helps later verification.
- Avoid `source:` and `confidence:` on routine structure records such as obvious surfaces and zones.
- Include useful sections when supported by evidence: product terminology, audience, voice rules, example policy, syntax preservation, and repo-specific verification rules.
