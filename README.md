# Agent User Doc Preset

**Preset 0.2.0** · **Readiness method `content-8.v2`** · [Changes](CHANGELOG.md)

Two portable [Agent Skills](https://agentskills.io/) help an agent work in an existing documentation repository. **Scan** to establish where to read, where to edit, and which local conventions to follow. **Maintain** to write, restructure, or review user-facing docs using those conventions.

## Install

Copy the `skills/scan-user-docs/` and `skills/maintain-user-docs/` directories, including their templates and references, to your agent's skill directory (for example, `.agents/skills/` in your project). Or ask your agent:

> Install the two skill folders from https://github.com/AlexJameson/agent-user-doc-preset into this repo's `.agents/skills/`. Report their paths; don't scan yet.

No separate agent definition, slash commands, or release archive is needed. Either skill can be installed on its own.

## First use

| What you want | What to ask |
|---|---|
| Learn the repo's conventions | “Use `scan-user-docs` to identify our docs sources, edit boundaries, and placement rules. Show me what you would write.” |
| Write or change docs | “Use `maintain-user-docs` to add a token-refresh example to the authentication guide. Verify it against the API schema.” |
| Review without editing | “Review the getting-started guide. Show ordinary findings and all eight readiness dimensions.” |
| Upgrade existing contracts | “Scan our docs and update the default contracts. Preserve local guidance.” |

### What a large-repo scan can tell you

A scan discovers conventions and assesses the content it can verify. It starts with directory names, counts, and configuration. It chooses `normal` for a small docs root, `bounded` for representative sampling, or `control-plane-only` when the layout alone is the appropriate first target. Structural scans document coverage limits without a score.

For example, a multilingual product might have an editable source tree, a translation tree, and a generated Markdown bundle intended for search. The useful first result is **which tree to use for which task**, not a list of every page in all three trees.

On a large first pass the agent states its scope and budget up front: by default, at most **8 sampled files, 2,000 characters per file**. It stops earlier when the boundaries are clear. Expect a partial result: which files informed it, which areas remain unexamined, and one proposed next slice. For example: *“We checked root guidance and navigation, not individual services. Next, inspect the storage service's TOC, one operation, and its reference to establish placement and example conventions.”* Further sampling waits for your request.

## What gets written

The scan proposes five Markdown files under `.agents/docs-preset/`:

| Contract | What belongs there |
|---|---|
| `MANIFEST.md` | Registry of active contracts, including scoped extensions. |
| `TOOLING.md` | Source formats, build and preview commands, generated outputs, and edit boundaries. |
| `STYLE.md` | Local terms, audience, formatting conventions, and verification sources. |
| `STRUCTURE.md` | Where different kinds of docs belong and what to update when moving them. |
| `AGENT-READINESS.md` | Assessment metadata, results, findings, unverified claims and evaluation sample. |

The scan patches only the `Documentation Contracts` section of the root agent guide, preserving its filename (including `agents.md`). If absent, it creates `AGENTS.md`. It lists the files before writing and waits for confirmation unless you already requested the default writes.

Every scan includes readiness. Updating an older installation adds the missing contract and manifest entry in the same write. Standalone reviews are read-only.

The [report template](skills/scan-user-docs/templates/AGENT-READINESS.md) keeps successful checks and their evidence in the evaluation sample. Findings explain what failed and how to retest it. Put reusable editorial rules in `STYLE.md` and placement rules in `STRUCTURE.md`.

Contracts use Markdown headings for records and a backticked key on each field line:

```md
## Entry points
`repository`: `README.md` — contributor orientation and local build instructions.
`site`: `docs/index.md` — task entry point for API users.
```

## What scans and reviews measure

The eight dimensions are **discoverability, clarity and distinction, context independence, completeness, actionability, representation resilience, accuracy and consistency, and decision support**. Compare like samples within each language. A score describes the evidence collected for that sample.

Clarity now includes a separate test for ambiguous statements. For example, does “Cancel active jobs” include queued jobs? The reviewer checks the surrounding documentation for a definition, records the possible actions and flags any unresolved ambiguity. This is separate from checking whether readers can distinguish two similar names. Start a new baseline for `content-8.v2`.

The reader's intent comes from a link or heading already in the docs. For example, a “List all sessions” guide can select the right endpoint (**relevant**), return only one filtered page (**incomplete**), and use a parameter absent from the schema (**correctness gap**). The reviewer cites what it inspected, suggests an edit, and explains how to retest it. Frontmatter counts for what it communicates or what a local rule requires, not simply for existing.

A repeatable baseline reports passed/verified observations per factor and an equal-weight mean, with missing coverage disclosed. It describes the inspected sample, not the success rate of all agents or pages. See the [audit reference](skills/maintain-user-docs/references/agent-readiness.md), [requirements](REQUIREMENTS.md), and [preset evaluation cases](evals/README.md).

See the [assessment of this preset's own documentation](.agents/docs-preset/AGENT-READINESS.md) for a worked example.
