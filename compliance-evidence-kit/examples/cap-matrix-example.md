# Worked Example — Corrective Action Plan Matrix

> **Fictional.** Cedar Hollow Community Health Cooperative, the Regional Health Access Fund, both
> monitoring reports, and every finding, role, date and figure below are invented for demonstration.
> Not a client engagement.

---

## Basis

```
Instrument:        Corrective Action Plan Matrix
Subject:           Cedar Hollow Community Health Cooperative — RHAF monitoring response
Prepared:          Week 3 of engagement
Prepared by:       Documentation reviewer (external)
Source material:   RHAF Monitoring Report MR-1 (fiscal, 6 findings); RHAF Site Visit Memo SV-2
                   (programmatic, 3 findings)
Findings extracted: 9    Duplicates merged: 2    Rows in matrix: 7
Submission deadline: Day 45 from report issuance
Basis of rating:   references/severity-and-priority.md
```

---

## The matrix

| Finding ID | Source | Finding, as issued | Requirement cited | Pri | Sev | Root cause | Corrective action | Owner (role) | Closure evidence | Target | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|
| CH-01 | MR-1 §3.1 | *"Two purchases exceeding the procurement threshold lacked documentation of the selection basis."* | Award §4.2 | P0 | HIGH | Requisition workflow contains no step requiring selection documentation; procedure exists only in the Fiscal Manual and is not enforced at the point of purchase | Add a mandatory procurement checklist to the requisition form, blocking approval without a completed selection basis; reconstruct documentation for the two purchases where records permit | Finance Director | Revised requisition form showing the blocking field, plus completed checklists for both purchases or a memo stating why reconstruction was not possible | Day 30 | IN PROGRESS |
| CH-02 | MR-1 §3.2 · SV-2 §2 | *"Time-and-effort certifications could not be located for the second and third quarters."* | Award §4.1(d) | P0 | HIGH | Certification collection is a manual quarterly task with no owner named in any procedure; it was performed in Q1 and Q4 and lapsed between | Locate or reconstruct Q2–Q3 certifications; assign certification collection to a named role in the Fiscal Manual with a calendar trigger | Finance Director | Signed certifications for Q2–Q3 (or a memo documenting unavailability and the personnel charges affected), plus the amended Fiscal Manual section | Day 40 | NOT STARTED |
| CH-03 | MR-1 §3.3 | *"Award expenditures are not separately identifiable within the general ledger."* | Award §4.1(a) | P1 | HIGH | The award was set up in the accounting system before award-specific tracking was required; separation was added later as a spreadsheet rather than as ledger structure | Create award-specific ledger accounts; reclassify the current period; retire the parallel spreadsheet | Finance Director | Chart of accounts export showing the award accounts, plus a reclassification journal entry with supporting schedule | Day 45 | NOT STARTED |
| CH-04 | MR-1 §3.4 | *"The subrecipient risk assessment was dated subsequent to the initial disbursement."* | Award §4.3(b) | P1 | MEDIUM | Payment approval and risk assessment sit in different workflows with no dependency between them | Re-perform and date the assessment; add a disbursement hold to the payment workflow pending a completed assessment | Program Director | Completed and dated risk assessment, plus a screenshot of the payment workflow showing the hold condition | Day 35 | NOT STARTED |
| CH-05 | MR-1 §3.5 | *"The third-quarter financial report was submitted eight days after the required date."* | Award §4.5 | P2 | MEDIUM | No internal deadline exists ahead of the funder deadline; preparation begins when the funder deadline is noticed | Establish an internal deadline 10 days ahead of each funder deadline, with a calendar control and a named preparer | Finance Director | Reporting calendar showing internal and funder deadlines for all remaining periods, with the preparer named | Day 25 | CLOSED |
| CH-06 | MR-1 §3.6 · SV-2 §4 | *"Conflict-of-interest disclosures were not on file for all key personnel."* | Award §4.7 | P1 | MEDIUM | Disclosure collection covers board members through a board process; key staff are not covered by any equivalent process | Collect the two outstanding disclosures; add disclosure to staff onboarding and to the annual performance cycle | Executive Director | Completed disclosure forms for all key personnel, plus the revised onboarding checklist showing the added step | Day 30 | EVIDENCE PENDING |
| CH-07 | SV-2 §3 | *"The organization could not produce a written records retention schedule."* | Award §4.6 | P3 | LOW | Retention has been handled by individual judgment; no schedule was ever written | Adopt a one-page retention schedule naming record classes, retention periods, and custodian | Executive Director | Approved retention schedule with adoption date | Day 45 | NOT STARTED |

---

## Reconciliation

A reader must be able to confirm nothing was dropped.

| Source report | Findings issued | Rows in matrix | Merged into |
|---|---|---|---|
| MR-1 (fiscal) | 6 | 6 | — |
| SV-2 (programmatic) | 3 | 1 unique | SV-2 §2 → CH-02 · SV-2 §4 → CH-06 |
| **Total** | **9 issued** | **7 rows** | **2 merges** |

Both merges are the same underlying condition raised by two reviewers in different language. The
fiscal and programmatic wordings are preserved together in the `Source` column so neither reviewer's
finding disappears.

---

## Closure evidence index

Several findings close on one artifact. This is where the sequencing efficiency lives.

| Evidence artifact | Closes |
|---|---|
| Revised requisition form with blocking field | CH-01 |
| Completed procurement checklists (2) | CH-01 |
| Q2–Q3 certifications or unavailability memo | CH-02 |
| Amended Fiscal Manual — certification owner + retention schedule | CH-02, CH-07 |
| Chart of accounts export with award accounts | CH-03 |
| Reclassification journal entry with schedule | CH-03 |
| Subrecipient risk assessment, dated | CH-04 |
| Payment workflow screenshot showing hold | CH-04 |
| Reporting calendar with internal deadlines | CH-05 |
| Key-personnel disclosure forms | CH-06 |
| Revised onboarding checklist | CH-06 |

**One amendment to the Fiscal Manual closes two findings.** Producing it early is worth more than its
individual priority suggests.

---

## Critical path

```
CH-03 ledger separation
   └─ enables clean evidence production for CH-02 and CH-05
CH-06 disclosures
   └─ strengthens the CH-01 response by restoring the control that would have prevented it
CH-01 and CH-02 are P0 and gate the submission
```

Nothing else blocks. CH-05 is already closed and its evidence is available now, which makes it the
right first item in the submission package — a reviewer who opens on a closed finding reads the rest
differently.

---

## QA statement

```
QA performed:      Week 3
Checks run:        Every finding from both reports present exactly once; reconciliation reconciles;
                   every owner is a role; every closure evidence is an inspectable noun; no finding
                   text paraphrased; target dates respect the Day 45 deadline and dependency order
Result:            PASS
Known limitations: This matrix organizes findings as issued. It does not verify, re-audit, or dispute
                   any finding, does not perform any corrective action, and does not represent the
                   organization before the funder. All submissions are made by Cedar Hollow under its
                   own signature. Status reflects Week 3 and is not maintained after handoff.
```
