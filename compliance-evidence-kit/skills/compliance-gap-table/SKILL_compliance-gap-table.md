---
name: compliance-gap-table
description: >
  Build an audit-grade compliance gap table from a requirement set and a description of current
  practice. Use when an organization must show, requirement by requirement, where practice diverges
  from an obligation — for an inspection, an audit response, an accreditation review, a grant or
  contract compliance check, a standards adoption, or a readiness assessment. Produces a seven-column
  gap register where every gap traces to a cited requirement and carries a named recommendation and a
  stated business impact.
---

# Compliance Gap Table

Read `references/output-schemas.md` and `references/severity-and-priority.md` before producing the table.

## What this skill is for

Turning "we're probably not compliant" into a register where each divergence is stated once, cited to
its source, rated, assigned a recommendation, and given an impact. The register is the deliverable.
Everything else is supporting.

## Required inputs

Ask for these before starting. Do not infer them.

1. **The requirement set** — the standard, regulation, contract clause, funder condition, policy, or
   inspection criteria being assessed against. Needs to be the actual text or a precise citation, not
   a description of it.
2. **Current practice** — procedures, work instructions, screenshots, org chart, or interview notes
   describing what the organization actually does today.
3. **Scope boundary** — which requirements are in scope, and explicitly which are not.

If the requirement set is described rather than supplied, say so and stop. A gap table built against
a remembered standard is not defensible and will fail on first challenge.

## The seven columns

| Column | Contains |
|---|---|
| **Requirement** | The obligation, stated as the source states it |
| **Citation** | Standard, section, clause, page — precise enough for a reader to open it |
| **Required state** | What compliance would look like, in observable terms |
| **Observed practice** | What the organization does today, from supplied evidence only |
| **Gap** | The specific divergence — one sentence, no hedging |
| **Recommendation** | One named corrective action, actionable by a role that exists |
| **Impact** | What this costs the organization if unresolved — not a severity word, a consequence |

## Required workflow

1. Parse the requirement set into discrete, individually testable obligations. A paragraph containing
   three obligations becomes three rows.
2. For each requirement, locate the supporting evidence in the supplied practice material.
3. Classify the observed state. **This distinction is the core of the skill:**
   - `CONFORMS` — practice meets the requirement, and the evidence shows it.
   - `PARTIAL` — practice addresses the requirement incompletely.
   - `NONCONFORMS` — practice contradicts or omits the requirement.
   - `NO EVIDENCE FOUND` — the practice may or may not exist; nothing supplied demonstrates it.
4. Assign severity per `references/severity-and-priority.md`.
5. Write the recommendation as an action a named role can take, not as a restatement of the gap.
6. Write the impact as a consequence, not an adjective.
7. Run the QA pass in the final section.

## Decision discipline

**`NO EVIDENCE FOUND` is not `NONCONFORMS`.** Absence of evidence in what you were given is not
evidence of absence in the organization. Conflating them is the single most common defect in gap
work, it is unfair to the client, and it destroys the register's credibility the moment someone
produces the missing document. Say what you looked at and what you did not find in it.

**Every gap carries a citation or it does not go in the table.** A gap without a requirement behind it
is an opinion. Record it separately as an observation.

**Do not rate what you were not asked to rate.** Requirements outside the stated scope are listed in a
scope-exclusion note, not silently assessed.

**Do not recommend the remediation you would like to sell.** The recommendation follows from the gap.

**State the assessment basis.** Every table names what was reviewed, what was not, and the date. A gap
table with no stated basis cannot be relied on later, including by the person who wrote it.

## Output

Return, in this order:

1. **Assessment basis** — requirement set assessed, materials reviewed, materials requested but not
   provided, scope exclusions, date.
2. **The gap register** — the seven-column table, ordered by severity then by requirement sequence.
3. **Summary counts** — conforms / partial / nonconforms / no evidence found, and severity counts.
4. **Priority sequence** — the ordered list of what to close first and why that order.
5. **Observations** — anything material that is not a gap against a cited requirement.

## QA pass — run before delivering

- Every row has a citation a reader could open.
- Every gap statement is one sentence and contains no hedging language.
- Every recommendation names an action, not a condition.
- Every impact is a consequence, not a severity adjective.
- No `NONCONFORMS` rating rests on absent evidence.
- The materials-not-provided list is complete and honest.
- Counts in the summary reconcile to the rows in the table.

## Exclusions to state in any engagement built on this

This skill produces documentation. It does not perform an audit, certify compliance, represent anyone
before a regulator or auditor, or provide legal advice. Where a requirement's interpretation is
genuinely contested, route it to counsel and mark the row `INTERPRETATION REQUIRED` rather than
guessing.
