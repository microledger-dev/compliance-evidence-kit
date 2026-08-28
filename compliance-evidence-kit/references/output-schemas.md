# Output Schemas

Exact column specifications for the four registers. Follow these so instruments produced by different
skills, at different times, remain comparable and joinable.

Every register begins with a **basis block** and ends with a **QA statement**. Both are mandatory. A
register without a stated basis cannot be relied on later, including by its author.

---

## Basis block — required at the top of every register

```
Instrument:        <register type>
Subject:           <organization or artifact set, sanitized as required>
Prepared:          <date>
Prepared by:       <role or name — no credentials that are not held>
Source material:   <what was reviewed>
Requested, not provided: <what was asked for and not received>
Scope exclusions:  <what was deliberately not assessed, and why>
Basis of rating:   <the scale used>
```

`Requested, not provided` is not optional and is not an embarrassment. It is the line that protects
both parties.

---

## 1. Compliance gap table

| # | Column | Type | Rule |
|---|---|---|---|
| 1 | `Req ID` | ID | Stable; independent of source numbering |
| 2 | `Requirement` | Text | As the source states it |
| 3 | `Citation` | Text | Document, section, clause — openable by a reader |
| 4 | `Required state` | Text | Observable terms |
| 5 | `Observed practice` | Text | From supplied evidence only |
| 6 | `Status` | Enum | `CONFORMS` · `PARTIAL` · `NONCONFORMS` · `NO EVIDENCE FOUND` · `INTERPRETATION REQUIRED` |
| 7 | `Gap` | Text | One sentence, no hedging. Empty if `CONFORMS` |
| 8 | `Severity` | Enum | `CRITICAL` · `HIGH` · `MEDIUM` · `LOW` · `OBSERVATION` |
| 9 | `Recommendation` | Text | An action, actionable by a role that exists |
| 10 | `Impact` | Text | A consequence, not a severity adjective |

---

## 2. Corrective action plan matrix

| # | Column | Type | Rule |
|---|---|---|---|
| 1 | `Finding ID` | ID | Stable; survives report supersession |
| 2 | `Source` | Text | Report, section, issuer's own reference. Multiple sources allowed on one row |
| 3 | `Finding, as issued` | Text | **Verbatim.** Never paraphrased |
| 4 | `Requirement cited` | Text | What the issuer says was violated |
| 5 | `Priority` | Enum | `P0` · `P1` · `P2` · `P3` |
| 6 | `Severity` | Enum | As above |
| 7 | `Root cause` | Text | A condition, not a person |
| 8 | `Corrective action` | Text | Removes the cause |
| 9 | `Owner` | Role | **A role, never a named individual** |
| 10 | `Closure evidence` | Artifact | A noun a third party could inspect |
| 11 | `Target date` | Date | Or `TBD` with the blocker named |
| 12 | `Status` | Enum | `NOT STARTED` · `IN PROGRESS` · `EVIDENCE PENDING` · `CLOSED` · `DISPUTED` |

Must be accompanied by a **reconciliation table**: findings per source report vs. rows in the matrix,
showing merges. A reader must be able to confirm nothing was dropped.

---

## 3. Sanitization register

One block per artifact, all fifteen categories present including `N/A`.

| # | Column | Type | Rule |
|---|---|---|---|
| 1 | `Category` | Enum | 1–15 per the skill |
| 2 | `Risk present` | Text | What is actually in this artifact. `N/A` if none |
| 3 | `Required treatment` | Text | `REMOVE` · `REPLACE` · `GENERICIZE` · `REBUILD` · `NONE` |
| 4 | `Permitted replacement` | Text | Or `NONE` — mandatory `NONE` for contact information |
| 5 | `Clean-room test` | Question | Answerable without knowledge of the source |
| 6 | `Test result` | Enum | `PASS` · `FAIL` · `NOT RUN` |

Per-artifact verdict: `CLEARED` · `CLEARED WITH LABEL` · `REBUILD REQUIRED` · `NOT PUBLISHABLE`,
plus the required label text where applicable. Any `NOT RUN` result blocks a `CLEARED` verdict.

---

## 4. Evidence traceability matrix

**Forward:**

| # | Column | Type | Rule |
|---|---|---|---|
| 1 | `Req ID` | ID | Stable |
| 2 | `Requirement` | Text | As stated |
| 3 | `Citation` | Text | Openable |
| 4 | `Priority` | Enum | `P0`–`P3` |
| 5 | `Deliverable component` | Text | What satisfies it |
| 6 | `Evidence artifact` | Noun | A thing, not an activity |
| 7 | `Evidence location` | Text | Findable without asking the author |
| 8 | `Evidence class` | Enum | `DIRECT` · `ADJACENT` · `TRANSFERABLE` · `INFERRED` · `MISSING` |
| 9 | `Coverage` | Enum | `COVERED` · `PARTIAL` · `EVIDENCE PENDING` · `UNCOVERED` · `OUT OF SCOPE` |
| 10 | `Verified by / date` | Text | Who confirmed the artifact exists |

**Backward:**

| # | Column | Rule |
|---|---|---|
| 1 | `Component` | Every delivered component |
| 2 | `Traces to Req ID` | Or `UNMATCHED` |
| 3 | `Disposition` | `IN SCOPE` · `UNPRICED SCOPE` · `UNRECORDED REQUIREMENT` |

---

## QA statement — required at the bottom of every register

```
QA performed:      <date>
Checks run:        <the skill's QA pass items>
Result:            <PASS, or the specific items that failed>
Known limitations: <what this instrument does not establish>
```

`Known limitations` is what separates a professional instrument from a confident one. State plainly
what the register does not prove.
