---
name: audit-agent-readiness
description: >-
  Audit user-facing documentation information architecture and content for
  agent readiness. Use to identify discoverability and usability patterns,
  evidence-backed gaps, and guidance for writing or improving docs.
---

# Audit Agent Readiness

Assess whether agents can find and use information in user-facing docs. This
is a read-only audit: do not modify docs, contracts, configuration, or generated
files. Never require users to invent questions, provide evals, or explain a
test process. No score, weights, rankings, or prioritized backlog.

## Scope and evidence

Follow the user request and local rules. Read the manifest and relevant active
contracts when available, and optional `.agents/docs-preset/AGENT-READINESS.md`
if present. Identify user-facing source surfaces, navigation, canonical sources,
formats, includes, and generated-output boundaries. Agent configuration is not
user-facing docs unless explicitly in scope.

Use the requested target. For a small docset inspect relevant pages; for a large
one choose a representative, bounded sample across navigation, document types,
and important surfaces. State exactly what was inspected and what was not.
Follow actual links and trace includes where needed. Where sources use tabs,
components, includes, or generated content, distinguish source evidence from
what cannot be verified without rendering. Do not claim a site is accessible
or inaccessible from source alone.

Focus only on documentation information architecture and content. Do not audit
HTTP delivery, security, bot access, SEO, or whether the product offers MCP,
CLI, or other interfaces. Existing architecture patterns are evidence, not
mandatory templates. No extra page is required when a suitable existing page
can hold the information.

## Checks

Run and report all six in order:

1. **Path to the canonical answer**: Follow actual links from relevant entry
   points. Can a reader reach canonical guidance or an authoritative artifact?
   An unlinked filename in a script is not a descriptive navigation link.
2. **Distinguishable destinations**: Check navigation labels, page titles, and
   headings in context. Identify concrete ambiguity, not duplicate words alone.
3. **Meaning survives extraction**: Read sections with their own headings but
   without preceding prose. Identify actual missing subjects, referents,
   conditions, or units. Do not flag length or pronouns automatically.
4. **Procedures have recognizable outcomes**: For applicable how-tos and
   quickstarts, inspect required inputs, actions, and expected results, including
   directly linked context and example responses. Concepts are not procedures.
5. **Meaning survives plain-text reading**: Check whether meaning depends on
   color, icons, images, or visual layout of tabs and tables. Distinguish an
   actual loss of meaning from unsupported assumptions about rendering.
6. **Examples agree with their source**: Compare selected examples and prose
   to an identified authoritative source for field names, types, units,
   defaults, and limits where applicable. Cite both sides of any mismatch;
   absent authority or incomplete comparison means unverified.

Inspect frontmatter as evidence only when its effect is established: e.g. a
title used as a navigation label. Do not reward fields merely for existing or
assume metadata influences search. Record format-preservation facts in the
style or tooling contract, not duplicated in readiness guidance.

## Report

Show all six checks, even when passed or inapplicable. For each provide:

- **Met**, **Gap observed**, **Not applicable**, or **Unverified**.
- Scope and evidence: paths and sections or line references, concrete observed
  examples, and any limits. Mixed results must include both positive and negative
  examples. Use counts only with a meaningful inspected denominator.
- For a gap, describe the specific information architecture or content change
  that would address it. Do not add a page unless the evidence supports it.

Distinguish observations from inference; do not claim findings about unsampled
content. Do not imply static checks measure actual agent task success.

End with two proposed lists for `.agents/docs-preset/AGENT-READINESS.md`:
**Patterns to preserve** and **Observed gaps**, each containing actionable,
repo-specific items with evidence. Omit unsupported or empty items. Keep this
proposal in chat. If the user asks to record it, use `maintain-user-docs` or
otherwise request an explicit maintenance task; do not write during the audit.

The optional readiness contract complements the manifest, tooling, style, and
structure contracts. It is not created by a routine scan and must not be
recreated merely because a link exists. Register it in the manifest only when
explicitly created with substantive findings.
