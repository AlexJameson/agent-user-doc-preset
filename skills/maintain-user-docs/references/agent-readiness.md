# Agent-Readiness Review

Assess whether agents can find and use information in user-facing docs. This
is a read-only audit: do not modify docs, contracts, configuration, or generated
files. Never require users to invent questions, provide evals, or explain a
test process. Derive intent from the promise in a link, title, description, or
heading. Do not rank findings by priority.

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

For every documentation review or audit, assess and report all six in order,
within the user's requested scope. For a narrow request, do not expand the
requested work: report checks outside the scope as not applicable and explain
why. For writing or editing, apply relevant checks without requiring a full
review report.

1. **Path to the canonical answer**: Follow actual links from relevant entry
   points. Can a reader reach canonical guidance or an authoritative artifact?
   Resolve the target and fragment, including entries in a curated index when
   present. An unlinked filename in a script is not a descriptive navigation link.
2. **Distinguishable destinations**: Check navigation labels, page titles, and
   headings and descriptions in context. Does the destination deliver what the
   label promises? Compare sibling destinations. Count the effective title and
   summary once, whether supplied by frontmatter or visible prose.
3. **Meaning survives extraction**: Read sections with their own headings but
   without preceding prose. Identify actual missing subjects, referents,
   conditions, or units. Do not flag length or pronouns automatically.
4. **Procedures have recognizable outcomes**: For applicable how-tos and
   quickstarts, inspect required inputs, actions, and expected results, including
   directly linked context and example responses. Concepts are not procedures.
5. **Meaning survives plain-text reading**: Check whether meaning depends on
   color, icons, images, or visual layout of tabs and tables. Distinguish an
   actual loss of meaning from unsupported assumptions about rendering. Name the
   representation; check tab-to-code and header-to-value pairs, fence boundaries,
   and language labels where relevant.
6. **Examples agree with their source**: Compare selected examples and prose
   to an identified authoritative source for field names, types, units,
   defaults, and limits where applicable. Cite both sides of any mismatch;
   absent authority or incomplete comparison means unverified.

Inspect frontmatter as evidence only when its effect is established: e.g. a
title used as a navigation label. Do not reward fields merely for existing or
assume metadata influences search. Record format-preservation facts in the
style or tooling contract, not duplicated in readiness guidance.

## Report

Include an Agent Readiness section with all six checks, even when passed or
inapplicable, alongside ordinary documentation-review findings. For each provide:

- **Met**, **Gap observed**, **Not applicable**, or **Unverified**.
- Scope and evidence: paths and sections or line references, concrete observed
  examples, and any limits. Mixed results must include both positive and negative
  examples. Use counts only with a meaningful inspected denominator.
- For a gap, state what promise was missed, the smallest edit that closes it,
  and how to verify the result. Do not add a page unless the evidence supports it.

Distinguish observations from inference; do not claim findings about unsampled
content. Do not imply static checks measure actual agent task success.

For the same stated intent, distinguish **relevance** (right destination or
operation), **completeness** (enough information for the entire promised
result), and **correctness** (agreement with an identified authority). For
example, a guide promising all records can name the right endpoint, show only a
filtered page, and use an undocumented parameter. These are three judgments
about the evidence, not three extra points.

For a baseline, identify repeatable observations per factor (named page,
section or link, representation, and pass condition). Report passed / verified
and counts of unverified and inapplicable observations separately. Give each
applicable factor equal weight: average its pass percentage with those of the
other verified factors. If an applicable factor has no verified observations,
label the result partial; with no verified factors, give no score. Compare only
like samples. The percentage describes this sample, not the whole repository.

For a broader audit, propose Markdown-KV records under **Patterns to preserve**
and **Observed gaps** for `.agents/docs-preset/AGENT-READINESS.md`. Give each
item a heading, an `evidence` and `verify` field, and a `fix` for a gap. Use
backticked keys as in `` `verify`: Follow the link to the schema. `` Record
intent judgments, scope, date, and per-factor counts for a baseline. Keep this
proposal in chat. If the user asks to record it, perform a separate explicit
maintenance task; do not write during the audit.

The optional readiness contract complements the manifest, tooling, style, and
structure contracts. It is not created by a routine scan and must not be
recreated merely because a link exists. Register it in the manifest only when
explicitly created with substantive findings.
