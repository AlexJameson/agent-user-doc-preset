# Agent readiness — content-8.v2

Assess whether agents can find and use information in user-facing docs. Collect
evidence read-only. Scans include the assessment in the standard contract write.
Standalone reviews leave files unchanged. Never require users to invent questions, provide evals, or explain a
test process. Derive intent from the promise in a link, title, description, or
heading. Do not rank findings by priority.

## Scope and evidence

Follow the user request and local rules. Read the manifest and relevant active
contracts including `.agents/docs-preset/AGENT-READINESS.md`. On a first scan,
derive observations from the docs. Identify user-facing source surfaces, navigation, canonical sources,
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

For every scan or review, assess and report all eight dimensions in order,
within the user's requested scope. For a narrow request, do not expand the
requested work: report checks outside the scope as not applicable and explain
why. For writing or editing, apply relevant checks without requiring a full
review report.

1. **Discoverability**: Follow actual links from relevant entry
   points. Can a reader reach canonical guidance or an authoritative artifact?
   Resolve the target and fragment, including entries in a curated index when
   present. An unlinked filename in a script is not a descriptive navigation link.
2. **Clarity and distinction**: Check navigation labels, page titles, and
   headings and descriptions in context. Does the destination deliver what the
   label promises? Compare sibling destinations. Count the effective title and
   summary once. Check whether similar terms and example environments are distinguishable.
   Separately test **ambiguity within a statement**. For each sampled locale,
   select at least one consequential instruction, limit or condition. Quote it
   and pose a concrete boundary question. Read the surrounding explanation,
   examples and explicit references. Record the competing readings, the
   different actions they imply and the evidence that resolves them, if any.
   - **Met**: the wording or context establishes one answer for that task.
   - **Gap observed**: two plausible readings still lead to different actions.
     Name the missing qualification. A wording gap can be verified even when
     actual product behavior is unknown; never guess which reading is true.
   - **Unverified**: the relevant context could not be inspected. **Not
     applicable**: the sample contains no relevant instruction or condition.
   Use one stable ID per statement and decision. Do not award extra points
   for each interpretation or repeat the same gap under context independence.
   For example, “List active jobs with `state=running`” fixes the query's
   scope. “Cancel active jobs” may still leave queued jobs in doubt. A query
   example alone does not establish cancellation eligibility.
3. **Context independence**: Read sections with their own headings but
   without preceding prose. Identify actual missing subjects, referents,
   conditions, or units. Do not flag length or pronouns automatically.
4. **Completeness**: Trace the promised workflow across pages. Check prerequisites,
   permissions, dependencies, inputs and handoffs between steps. Can the reader
   complete the full stated task without inventing steps?
5. **Actionability**: Check usable examples, explained substitutions, expected
   outcomes and recovery from relevant errors. Distinguish syntax checks from
   actual execution. Concepts are not procedures.
6. **Representation resilience**: Check whether meaning depends on
   color, icons, images, or visual layout of tabs and tables. Distinguish an
   actual loss of meaning from unsupported assumptions about rendering. Name the
   representation; check tab-to-code and header-to-value pairs, fence boundaries,
   and language labels where relevant. Check whether critical information
   precedes commands or large blocks that could hide it. Sample repeated patterns
   across pages within budget and name the counting unit.
7. **Accuracy and consistency**: Compare selected examples and prose
   to an identified authoritative source for field names, types, units,
   defaults, and limits where applicable. Cite both sides of any mismatch;
   absent authority or incomplete comparison means unverified. Check versions,
   dates and consistency across pages, formats and locales where evidence permits.
8. **Decision support**: Check how readers choose among alternatives and identify
   applicable constraints. Distinguish documented support, explicit exclusions,
   undocumented behavior and unknowns. Missing schema fields alone do not prove rejection.

Inspect frontmatter as evidence only when its effect is established: e.g. a
title used as a navigation label. Do not reward fields merely for existing or
assume metadata influences search. Record format-preservation facts in the
style or tooling contract, not duplicated in readiness guidance.

## Report

Include an Agent Readiness section with all eight dimensions, even when passed or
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

For each scan baseline, identify repeatable observations per factor (stable ID, named page,
section or link, representation, and pass condition). Report passed / verified
and counts of unverified and inapplicable observations separately. Give each
applicable factor equal weight: average its pass percentage with those of the
other verified factors. If an applicable factor has no verified observations,
label the result partial; with no verified factors, give no score. Compare only
like samples. Start a separate baseline when the method or sample changes.
Round only the final score to one decimal, half up. The percentage describes
this sample, not the whole repository.

Use these five sections in `.agents/docs-preset/AGENT-READINESS.md`:

1. **Assessment metadata** — date, method version, source revision (identify
   local changes), scope, scan mode, representations and exclusions.
2. **Results** — coverage, dimension counts and score by locale where measurable.
3. **Findings** — failed IDs, affected locales, evidence, minimal correction and
   retest. Keep intent judgments with the relevant finding.
4. **Unverified claims** — identify claims, missing sources and verification steps.
5. **Evaluation sample** — stable IDs, targets, pass conditions and actual
   outcomes with evidence for each locale. Include successful checks here.

Use Markdown-KV records with backticked keys. Migrate earlier positive examples
into the sample without losing their evidence or retests. Keep reusable writing
and placement rules in `STYLE.md` and `STRUCTURE.md`. If a section has no
observations, explain why. For a structural scan document boundaries and missing
evidence without scoring. Never exceed the budget to fill the report.
Reuse comparable observations and keep different methods distinct.
Standalone reviews report in chat. Apply the parent skill's write rules.
