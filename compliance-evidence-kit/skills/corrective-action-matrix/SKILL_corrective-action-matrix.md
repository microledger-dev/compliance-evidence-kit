---
name: corrective-action-matrix
description: >
  Consolidate findings issued across one or more audit, inspection, review, or assessment reports into
  a single corrective action plan matrix — one row per finding, one owner, one defined closure
  evidence type. Use when an organization has received findings and has no single tracker showing who
  owns what and what would prove it closed. Use for regulator or auditor findings, internal audit
  reports, accreditation surveys, grant monitoring letters, and QMS nonconformities.
---

# Corrective Action Plan Matrix

Read `references/output-schemas.md` and `references/severity-and-priority.md` first.

## What this skill is for

Findings arrive scattered across reports, in the issuer's language, with no owner and no definition of
what closure looks like. This turns them into one instrument where every finding appears exactly once,
carries an accountable role, and names the artifact that will prove it closed.

## The rule that makes this defensible

**Closure evidence must be an artifact class a third party could inspect.**

Not "confirmed complete." Not "process updated." A document, a signed record, a system export, a
training roster, a dated photograph, a test result. If a finding's closure evidence cannot be named,
the corrective action is not yet specific enough — send it back rather than writing something vague.

## Required inputs

1. **The findings, as issued** — the source reports themselves, not a summary of them.
2. **The organization's roles** — an org chart or role list, so owners can be assigned to positions.
3. **Current remediation status** — anything already underway.
4. **The submission deadline**, if one exists.

## The matrix columns

| Column | Contains |
|---|---|
| **Finding ID** | Stable identifier assigned here; keeps working when reports are superseded |
| **Source** | Report name, section, and the issuer's own finding reference |
| **Finding, as issued** | The issuer's words. Do not paraphrase, soften, or improve them |
| **Requirement cited** | What the issuer says was violated |
| **Priority** | Per `references/severity-and-priority.md` |
| **Root cause** | Why it happened — condition, not blame |
| **Corrective action** | The specific action that removes the cause |
| **Owner** | A **role**, never a named individual |
| **Closure evidence** | The inspectable artifact that will prove it |
| **Target date** | Realistic, and tied to the deadline where one exists |
| **Status** | `NOT STARTED` · `IN PROGRESS` · `EVIDENCE PENDING` · `CLOSED` · `DISPUTED` |

## Required workflow

1. Extract every finding from every supplied report. Cross-reference duplicates — the same issue
   raised in two reports is **one row with two sources**, never two rows.
2. Preserve the issuer's language verbatim in the `Finding, as issued` column.
3. Assign a stable Finding ID that does not depend on the source report's numbering.
4. Separate the finding from its cause. The issuer states a condition; the root cause is why the
   condition exists. Corrective actions that address the condition without the cause reopen.
5. Assign an owner by role. Named individuals leave; roles persist, and a matrix full of departed
   staff is worthless at the next review.
6. Name the closure evidence. Apply the rule above without exception.
7. Set target dates against the deadline, sequencing dependencies.
8. Run the QA pass.

## Decision discipline

**Do not verify, re-audit, or dispute the findings.** This instrument organizes findings as issued.
Where the organization genuinely disputes one, mark it `DISPUTED`, record the basis in one line, and
leave the finding text intact. Never quietly rewrite a finding into something easier to close.

**Do not perform the corrective actions.** The matrix is the plan and its evidence architecture. The
organization remediates.

**Do not represent anyone before the issuer.** All submissions are made by the organization under its
own signature.

**Root cause is a condition, not a person.** "Procedure did not specify a review step" is a root cause.
"Staff did not follow the procedure" is usually a symptom of one.

**Every finding appears exactly once.** Duplication across rows is the defect that makes these
instruments untrustworthy, because closure counts stop reconciling.

## Output

1. **Matrix basis** — reports consolidated, date range, total findings extracted, duplicates merged,
   deadline if any.
2. **The matrix** — ordered by priority, then by source report.
3. **Reconciliation** — findings in each source report vs. rows in the matrix, showing the merge.
   A reader must be able to confirm nothing was dropped.
4. **Closure evidence index** — every distinct evidence artifact named, and which findings it closes.
   Several findings often close on one artifact; that is the efficiency worth surfacing.
5. **Critical path** — which findings must close first, and what blocks what.

## QA pass — run before delivering

- Every finding in every source report appears in the matrix exactly once.
- The reconciliation reconciles.
- Every row has an owner that is a role.
- Every row names a closure evidence artifact a third party could inspect.
- No finding text has been paraphrased.
- Disputed findings retain the issuer's original wording.
- Target dates respect the deadline and the dependency order.

## Exclusions to state in any engagement built on this

No performance of corrective actions. No audit, re-audit, or independent testing of findings. No
representation before any regulator, auditor, or oversight body. No ongoing status maintenance after
handoff — the matrix is delivered populated to current state, and updating it belongs to the
organization.
