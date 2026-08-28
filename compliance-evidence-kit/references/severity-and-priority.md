# Severity and Priority

One scale, used by all four skills, so a gap table, a corrective action matrix, and a traceability
matrix produced for the same organization can be read side by side without translation.

---

## Severity — how bad is the condition

Severity describes the **finding**. It does not change based on how hard the fix is.

| Level | Definition | Test |
|---|---|---|
| **CRITICAL** | Creates immediate exposure: regulatory violation in progress, safety consequence, unprotected sensitive data, or a condition the organization is presently obligated to report | Would a regulator, auditor, or counsel need to know today? |
| **HIGH** | Requirement is not met and the failure is demonstrable to an outside reviewer | Would this be written up at the next review? |
| **MEDIUM** | Requirement is partially met, or met without documentation sufficient to demonstrate it | Could the organization prove compliance if asked? |
| **LOW** | Requirement is met but the practice is fragile, undocumented, or dependent on one person | Would this survive that person leaving? |
| **OBSERVATION** | Not a requirement failure. Worth recording; not a gap | Is there a citation behind it? If no, it is an observation |

**Severity is assigned from the condition, never from the remedy.** A critical finding with a
five-minute fix is still critical. Downgrading severity because remediation is easy is the most common
way these registers lose their meaning.

---

## Priority — what gets attention first

Priority describes the **response**. It combines severity with deadline pressure and dependency.

| Level | Meaning |
|---|---|
| **P0** | Blocks a submission, a deadline, or another finding's closure. Nothing proceeds around it |
| **P1** | Required for the current cycle. Has a date |
| **P2** | Required, not date-bound this cycle |
| **P3** | Improvement. Do when capacity permits |

**Severity and priority are independent.** A LOW finding can be P0 if a submission deadline depends on
it. A HIGH finding can be P2 if it is blocked by a P0 elsewhere and cannot start. Recording both, and
letting them disagree, is what makes the register usable for sequencing rather than just for alarm.

---

## Sequencing rules

1. **P0 before everything**, regardless of severity.
2. Within a priority band, order by severity.
3. Within a severity band, order by **dependency** — findings that unblock others go first.
4. Where several findings close on one evidence artifact, group them. Producing that artifact once
   closes them together, and surfacing this is usually the largest efficiency in the register.

---

## Rating discipline

**Rate what the evidence supports.** Where the evidence is thin, rate lower and say why, rather than
rating high and hedging in prose.

**Do not inflate to create urgency.** A register where everything is CRITICAL is a register nobody
sequences from. If more than roughly a fifth of findings are CRITICAL, re-examine the scale
application before delivering.

**Do not deflate to protect a relationship.** A finding softened at issue is a finding the client
discovers from someone else later, at higher cost.

**Record the rater and date.** Ratings are judgments and judgments have authors. A register that
cannot say who rated it and when cannot be defended when challenged.
