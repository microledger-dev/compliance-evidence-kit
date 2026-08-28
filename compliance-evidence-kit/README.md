# Compliance Evidence Kit

Four audit-grade instruments for turning compliance obligations, audit findings, and confidential work
product into defensible records.

Most compliance tooling for coding agents is about writing secure code. This is about the other half
of the job: producing the **documentation an auditor, regulator, funder, board, or client will
accept** — and being honest about what the evidence does and does not establish.

MIT licensed. No hooks, no scripts, no MCP servers, no network calls. Four `SKILL.md` files, three
shared references, and four fully worked examples on synthetic data.

---

## The four skills

| Skill | Answers | Produces |
|---|---|---|
| **compliance-gap-table** | Where does practice diverge from the requirement? | A seven-column gap register where every gap cites a requirement, carries a named recommendation, and states a consequence |
| **corrective-action-matrix** | Who owns each finding, and what would prove it closed? | One row per finding, consolidated across reports, with a role owner and an inspectable closure artifact |
| **sanitization-clean-room** | What of this confidential work may safely be published? | A fifteen-category register with a written clean-room test per category, and a per-artifact clearance verdict |
| **evidence-traceability-matrix** | Can we prove each obligation was met? | A bidirectional matrix — requirements to evidence, and deliverables back to requirements |

---

## Four habits that make these instruments defensible

Everything else in this kit is formatting. These are the substance.

**1. `NO EVIDENCE FOUND` is not `NONCONFORMS`.**
Absence of evidence in what you were given is not evidence of absence in the organization. Conflating
them is the most common defect in gap work, it is unfair to the subject, and the register loses its
credibility the moment the missing document is produced.

**2. Closure evidence is a noun someone else could inspect.**
Not "confirmed complete." A signed roster, a system export, a dated configuration screenshot. If the
artifact cannot be named, the corrective action is not yet specific enough.

**3. A clean-room test is answerable by a reader who never saw the source.**
*"Could a reader determine which organization this came from?"* A test that requires knowledge of the
original to evaluate is not a test.

**4. Coverage runs both directions.**
Forward finds obligations nobody satisfied. Backward finds work nobody asked for — which is either
unpriced scope or a requirement someone understood but never wrote down. Both matter, and they have
different fixes.

---

## Where these apply

Grant and award compliance · regulatory inspection response · internal and external audit findings ·
accreditation and survey readiness · quality management system nonconformities · contract deliverable
verification · standards adoption · portfolio and case-study clearance for consultants and firms
bound by confidentiality.

Sector-independent. The worked examples use a nonprofit health scenario; the instruments do not
care.

---

## Install

```
/plugin marketplace add <this repository>
/plugin install compliance-evidence-kit
```

Then invoke a skill by name, or simply describe the task — the descriptions are written to route on
natural phrasing like *"we got audit findings and no tracker,"* or *"I need to know what of this I can
publish."*

---

## Worked examples

[`examples/`](examples/) carries a complete engagement across all four instruments — a fictional
nonprofit responding to fictional funder findings. **Every organization, person, finding, date and
figure in the examples is invented.** They are demonstration artifacts, not client work product and
not testimonials.

They are deliberately short. The point is the column discipline, not the volume.

---

## What this kit does not do

Stated plainly, because the boundary is the professionalism:

- It **does not perform an audit** and expresses no audit opinion.
- It **does not certify compliance** with any standard, regulation, or award condition.
- It **does not provide legal advice.** Where a requirement's interpretation is genuinely contested,
  the correct output is `INTERPRETATION REQUIRED`, routed to counsel.
- It **does not verify or dispute findings** — it organizes them as issued.
- It **does not represent anyone** before a regulator, auditor, funder, or oversight body.
- It **does not establish that an artifact's contents are adequate** — only that a named artifact
  exists and can be inspected.

The sanitization skill in particular reduces risk; it does not eliminate it. Confidentiality
agreements govern over every default in this kit, and where terms are ambiguous the question belongs
to counsel rather than to a register.

---

## Safety posture

This plugin contains **no executable code**. No hooks, no scripts, no install steps, no MCP servers,
no network calls, no telemetry, no credential access. It is markdown instructions and markdown
examples. Nothing here runs; the model reads it.

That is a deliberate design choice given the current state of the agent-skill supply chain, and it
means the entire kit can be reviewed by reading it.

---

## References

- [`references/severity-and-priority.md`](references/severity-and-priority.md) — one severity and
  priority scale shared across all four instruments, so registers produced at different times remain
  comparable
- [`references/evidence-classes.md`](references/evidence-classes.md) — evidence strength, proof class,
  and the three distinct ways a thing can be absent
- [`references/output-schemas.md`](references/output-schemas.md) — exact column specifications, plus
  the mandatory basis block and QA statement

---

## Contributing

Issues and pull requests welcome — see [`CONTRIBUTING.md`](CONTRIBUTING.md). The bar for a change is
that it makes an instrument more defensible under challenge, not that it adds a column.

## License

MIT. See [`LICENSE`](LICENSE).
