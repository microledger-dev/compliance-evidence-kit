# Worked Example — Sanitization Clean-Room Register

> **Fictional.** Cedar Hollow Community Health Cooperative and every artifact, name, figure and system
> below are invented for demonstration. Not a client engagement.

---

## Batch basis

```
Instrument:        Sanitization Clean-Room Register
Batch:             3 artifacts from the Cedar Hollow remediation engagement
Confidentiality:   Consulting agreement §8 — client identity confidential indefinitely; work product
                   may be described in generic terms with client identity removed
Intended surface:  Public professional portfolio, indexed by search engines
Prepared:          Week 6
```

The confidentiality term is the governing constraint and it is stricter than the defaults in the
skill. Where they differ, the agreement wins.

---

## Artifact 1 — Corrective Action Plan Matrix

| # | Category | Risk present | Treatment | Permitted replacement | Clean-room test | Result |
|---|---|---|---|---|---|---|
| 1 | Client / employer identity | "Cedar Hollow Community Health Cooperative" ×14; "Regional Health Access Fund" ×9 | REMOVE | "a community health nonprofit"; "a regional health funder" | Could a reader name the organization or the funder? | PASS |
| 2 | Personal names | None — all owners recorded as roles | NONE | — | Could a reader identify any individual? | PASS |
| 3 | Contact information | None in body; **document properties carry the preparer's email** | REMOVE | **NONE** | Does any contact detail appear in the file, its properties, or any linked destination? | PASS |
| 4 | Financial figures | None — matrix carries no dollar amounts | NONE | — | Could a reader reconstruct the client's financial position? | PASS |
| 5 | Dates and ranges | Report issuance date; Day 45 deadline; target dates | REPLACE | Relative periods — "Day 30", "Day 45" retained as relative; absolute dates removed | Could a reader place this engagement in a specific calendar period? | PASS |
| 6 | Contract / file identifiers | "MR-1", "SV-2" are the funder's own report references | GENERICIZE | "Report A", "Report B" | Could a reader locate the source reports in any public system? | PASS |
| 7 | Logos / letterhead | Client logo in the header; footer bearing the consulting entity | REMOVE | Plain header | Does any branding remain, including in embedded images? | PASS |
| 8 | Internal system names | "Finance share", "Ops share", "HR share" | GENERICIZE | "shared drive" | Could a reader infer the client's systems or tenancy? | PASS |
| 9 | Geographic identifiers | None | NONE | — | Could a reader place the organization geographically? | PASS |
| 10 | Credentials / secrets | None | NONE | — | Are any keys, tokens, or credentials present? | PASS |
| 11 | Third-party IP | Award-condition text quoted from the funder agreement | REPLACE | Paraphrase the condition; do not reproduce the funder's text | Is any third party's copyrighted text reproduced? | PASS |
| 12 | Regulated / protected data | None — no patient or personnel data in the matrix | NONE | — | Is any regulated data category present? | PASS |
| 13 | Tracked changes / comments | **Four unresolved reviewer comments, one containing an internal admission about a prior finding** | REMOVE | NONE | Does any comment, tracked change, or revision remain? | PASS |
| 14 | Document metadata | **Author name, company field, and full local file path present in properties** | REMOVE | Blank | Do the file properties reveal the author, the organization, or the file system? | PASS |
| 15 | Embedded / live links | Two links to the client's internal shared drive | REMOVE | Plain text | Does any link resolve to a client system or reveal a tenant name? | PASS |

**Verdict:** `CLEARED WITH LABEL`
**Label:** *Illustrative anonymized case; not a client testimonial. Organization, funder, and identifiers replaced.*
**Effort:** 1 hr

---

## Artifact 2 — Ledger separation before/after screenshot

| # | Category | Risk present | Treatment | Clean-room test | Result |
|---|---|---|---|---|---|
| 1 | Client identity | Organization name in the accounting system header | REMOVE | Could a reader name the organization? | PASS |
| 4 | Financial figures | **Live account balances across 6 award accounts and 14 general accounts** | REPLACE | Could a reader reconstruct the client's financial position? | **FAIL** |
| 8 | Internal system names | Accounting platform visible in the window chrome | GENERICIZE | Could a reader infer the client's systems? | PASS |
| 14 | Document metadata | Screenshot carries device and application context | REMOVE | Do the properties reveal the device or environment? | PASS |
| *(others)* | | Not applicable | — | | — |

**Verdict:** `REBUILD REQUIRED`

The finance-figure test fails and cannot be fixed by redaction: black boxes over a balance column
still communicate the column's shape, and a screenshot cannot be partially edited without visible
tampering. **Rebuild the view in a spreadsheet with synthetic non-round values.** Roughly 90 minutes,
and the rebuilt version tests clean on all fifteen.

---

## Artifact 3 — Client's original monitoring reports (MR-1, SV-2)

Assessed and stopped at category 11.

| # | Category | Risk present | Treatment | Result |
|---|---|---|---|---|
| 11 | Third-party IP | The reports are the **funder's** work product, not the consultant's and not the client's to license | — | **NOT TREATABLE** |
| 12 | Regulated / protected data | Site-visit memo references individual staff performance | — | **NOT TREATABLE** |

**Verdict:** `NOT PUBLISHABLE`

Neither category can be treated. The reports belong to a third party who has granted no licence, and
the programmatic memo contains individual performance content. No amount of redaction makes a document
publishable when the document itself is not yours to publish. The **method** demonstrated in
responding to them is publishable — via Artifact 1 — and that is the correct route.

---

## Aggregation check

Cleared artifacts assessed together: could Artifact 1 and the rebuilt Artifact 2, read side by side,
re-identify the organization?

- Sector, scale, and the funder relationship are visible in combination.
- Three clinics, one subrecipient, and an eight-finding remediation is a specific profile.
- **Mitigation applied:** the site count and subrecipient count were removed from the rebuilt
  Artifact 2, and Artifact 1's summary counts were retained without the organizational detail.

**Result: PASS after mitigation.** Aggregation is where individually cleared artifacts fail, and it
only surfaces if the batch is assessed as a batch.

---

## Batch summary

| Artifact | Verdict | Effort |
|---|---|---|
| Corrective action plan matrix | CLEARED WITH LABEL | 1 hr |
| Ledger separation screenshot | REBUILD REQUIRED | 1.5 hrs |
| Funder monitoring reports | NOT PUBLISHABLE | — |

**Two of three publishable. One not, for a reason that no amount of effort changes.** That is a normal
and healthy outcome — a batch where everything clears usually means the register was not applied
honestly.

---

## QA statement

```
QA performed:      Week 6
Checks run:        All 15 categories assessed per artifact including N/A; every clean-room test
                   answerable without knowledge of the source; every test executed and recorded;
                   document metadata checked on every file; every link destination checked;
                   aggregation assessed across the batch; labels assigned
Result:            PASS
Known limitations: Clearance is against the consulting agreement §8 as supplied and the stated
                   publication surface. A different surface, or a change in the agreement, requires
                   re-assessment. This register is not legal advice; where confidentiality terms are
                   ambiguous, the question belongs to counsel.
```
