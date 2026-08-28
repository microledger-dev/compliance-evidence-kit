---
name: evidence-traceability-matrix
description: >
  Build a bidirectional requirements traceability matrix where every requirement traces to an
  inspectable evidence artifact and every delivered component traces back to a requirement. Use when
  work is being delivered with no way to prove each obligation was met, when a contract or standard
  requires demonstrable coverage, or when someone must answer "prove requirement X was satisfied"
  without convening a meeting. Surfaces both uncovered requirements and unsupported deliverables.
---

# Evidence Traceability Matrix

Read `references/output-schemas.md` and `references/evidence-classes.md` first.

## What this skill is for

Most requirement lists are task lists in disguise — you can tick every box without producing anything.
This produces a matrix where **completion means an artifact a third party could inspect exists**, and
where coverage is checked in both directions.

## The rule that makes this different from a checklist

**Every requirement names an artifact, and the artifact names a location.**

`COMPLETE` is not a status a person asserts. It is a claim that resolves to a file, a record, a system
export, a signed document, or a dated observation that someone other than the author could open and
check. If a requirement's evidence cannot be named and located, its status is `EVIDENCE PENDING`, not
`COMPLETE` — however finished the work feels.

## Bidirectional coverage — both directions matter

**Forward:** requirement → deliverable component → evidence artifact.
Catches obligations nobody satisfied.

**Backward:** deliverable component → the requirement it satisfies.
Catches work that was done for no stated reason — usually scope creep, sometimes a requirement
somebody understood but never wrote down.

A matrix that runs only forward misses half the value. Run both.

## Required inputs

1. **The requirement source** — contract, statement of work, standard, regulation, funder condition,
   or accepted brief. The actual text.
2. **The deliverable set** — what has been produced, or what is planned.
3. **Evidence locations** — where artifacts live, in enough detail that a reader could find them.
4. **The acceptance criteria as currently understood**, if they exist separately.

## The matrix columns

| Column | Contains |
|---|---|
| **Req ID** | Stable identifier assigned here |
| **Requirement** | The obligation, as the source states it |
| **Citation** | Source document, section, clause |
| **Priority** | Per `references/severity-and-priority.md` |
| **Deliverable component** | What satisfies it |
| **Evidence artifact** | The specific inspectable thing |
| **Evidence location** | Where a reader would find it |
| **Evidence class** | Per `references/evidence-classes.md` |
| **Coverage** | `COVERED` · `PARTIAL` · `EVIDENCE PENDING` · `UNCOVERED` · `OUT OF SCOPE` |
| **Verified by / date** | Who confirmed the artifact exists, and when |

## Required workflow

1. Decompose the requirement source into individually testable obligations. One sentence containing
   three obligations becomes three rows.
2. Assign stable Req IDs that survive renumbering in the source.
3. Map each requirement forward to a deliverable component.
4. Name the evidence artifact — a thing, not an activity. "Training delivered" is an activity;
   "signed attendance roster, 14 attendees" is an artifact.
5. Record the location precisely enough to be found without asking the author.
6. Classify the evidence per the evidence-class reference. Be honest about `INFERRED`.
7. Run the backward pass: list every deliverable component and name the requirement it satisfies.
   Anything unmatched is flagged.
8. Compute coverage in both directions.
9. Run the QA pass.

## Decision discipline

**Do not mark `COVERED` on the strength of an assertion.** Someone saying the work was done is not the
artifact. Mark `EVIDENCE PENDING` and name what would close it.

**Do not invent Req IDs that mirror the source's numbering.** Sources get renumbered between revisions;
a matrix keyed to superseded numbering silently breaks.

**An artifact is a noun.** If the evidence column contains a verb phrase, it is not yet evidence.

**Unmatched deliverables are findings, not noise.** A component satisfying no requirement is either
unpriced scope or an unrecorded requirement. Both matter, and they have different fixes.

**Out of scope is a real status.** Requirements deliberately excluded are recorded as `OUT OF SCOPE`
with the reason, never omitted. An omitted requirement looks like an oversight forever.

## Output

1. **Matrix basis** — requirement source and version, deliverable set, date, scope exclusions.
2. **The forward matrix** — every requirement, ordered by priority then Req ID.
3. **The backward register** — every deliverable component and the requirement it traces to.
4. **Coverage summary** — counts by status, in both directions.
5. **Gap register** — uncovered requirements and unsupported components, each with what would close it.
6. **Evidence index** — every distinct artifact, and which requirements it supports. Artifacts that
   support several requirements are the ones worth building first.

## QA pass — run before delivering

- Every requirement in the source appears exactly once.
- Every Req ID is stable and independent of source numbering.
- Every `COVERED` row names an artifact that is a noun and a location a stranger could use.
- No `COVERED` status rests on an assertion.
- The backward pass has been run and every deliverable component is accounted for.
- Coverage counts reconcile in both directions.
- Out-of-scope requirements are listed with reasons, not omitted.

## Exclusions to state in any engagement built on this

This produces a coverage instrument. It does not verify that the underlying work is correct, does not
audit the evidence artifacts themselves, and does not certify compliance with the source requirements.
It establishes that a named artifact exists and can be inspected — not that its contents are adequate.
