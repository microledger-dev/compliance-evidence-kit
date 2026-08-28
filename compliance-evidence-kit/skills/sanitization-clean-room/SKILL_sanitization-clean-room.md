---
name: sanitization-clean-room
description: >
  Determine what may safely be published from confidential work product, using a fifteen-category
  sanitization register where every category carries a written clean-room test. Use when a
  professional or firm wants to publish case studies, portfolio samples, conference material, or
  marketing examples drawn from client or employer work and cannot tell what is safe to show. Produces
  a per-artifact clearance decision with the exact redactions required and a pass/fail test for each.
---

# Sanitization Clean-Room Pass

Read `references/output-schemas.md` before producing the register.

## What this skill is for

Most confidential work cannot be published as-is and most of it can be published in some form. The
difference is a documented treatment per risk category and a written test that says whether the
treatment worked. This produces both, per artifact.

## The clean-room test — the concept that makes this work

For each category, write a question answerable **by a reader who has never seen the source material**.
If that reader could answer it, the sanitization failed.

> *"Could a reader determine which organization this came from?"*
> *"Could a reader identify any individual described here?"*
> *"Could a reader reconstruct the client's financial position from the figures shown?"*

A test that requires knowledge of the original to evaluate is not a test. That is the whole discipline.

## Required inputs

1. **The candidate artifacts** — three to ten is a workable batch.
2. **Any confidentiality terms** — NDA, employment agreement, contract clause, or a statement that
   none exist. Where terms exist, they override every default in this skill.
3. **The intended publication surface** — a portfolio, a public site, a conference deck, a marketplace
   listing. Surface changes the risk.

## The fifteen categories

Assess every artifact against all fifteen. Most will be `N/A`; the ones that are not are the work.

| # | Category | Typical treatment |
|---|---|---|
| 1 | Client / employer identity | Remove; replace with a sector-and-scale descriptor |
| 2 | Personal names | Remove; replace with role titles |
| 3 | Contact information | **Delete, never replace** — see below |
| 4 | Financial figures | Replace with synthetic non-round values, or state a range |
| 5 | Dates and date ranges | Convert to relative periods (W1–W10, Year 1) |
| 6 | Contract, file, and matter identifiers | Remove entirely |
| 7 | Logos, letterhead, and branding | Remove, including embedded images |
| 8 | Internal system and platform names | Genericize |
| 9 | Geographic identifiers | Broaden until non-identifying |
| 10 | Credentials, keys, and secrets | Remove and **rotate** — publication is disclosure |
| 11 | Third-party intellectual property | Remove, or confirm a licence permits reuse |
| 12 | Regulated or protected data | Remove; if it cannot be removed, the artifact is not publishable |
| 13 | Tracked changes and comments | Strip — these carry unresolved internal admissions |
| 14 | Document metadata | Strip author, company, file path, revision history |
| 15 | Embedded and live links | Remove; internal links leak tenant and system names |

## Two categories that fail most often

**Metadata (14).** A visually clean document routinely carries the author's name, employer, and full
local file path in its properties. Word, Excel, PowerPoint and PDF all do this. Screenshots carry
device and application context. Check properties before publication, every time. This is the single
most common sanitization failure and it is invisible on the page.

**Tracked changes and comments (13).** Reviewer comments are candid by nature and frequently contain
admissions the organization would never publish. They survive a visual read because they are not
visible in the default view.

## Contact information is deleted, not replaced

Category 3 has no permitted replacement. On marketplace and freelance-platform portfolios, contact
details in an uploaded file — **or on any site the file links to** — commonly violate platform terms.
The link inherits the prohibition. Delete the line rather than substituting a placeholder, and check
the destination of every link.

## Required workflow

1. For each artifact, walk all fifteen categories.
2. For each applicable category, record: the risk present, the required treatment, the permitted
   replacement (or `NONE`), and the clean-room test.
3. Apply the treatment.
4. **Execute each clean-room test against the treated artifact**, and record the result. An untested
   register is a plan, not a clearance.
5. Issue a per-artifact verdict: `CLEARED` · `CLEARED WITH LABEL` · `REBUILD REQUIRED` · `NOT
   PUBLISHABLE`.
6. Assign the required label where one applies.

## Rebuild vs. redact

Some artifacts cannot be redacted safely and must be **rebuilt** — reconstructed from the method with
synthetic content. Rebuild when: the structure itself is the confidential content (a system inventory,
a data-lineage map, an org chart); redaction would leave the document unreadable; or the source is a
scanned image where redaction cannot be verified. **Never rely on a black box drawn over text in a
PDF.** Removing the underlying content is required, not covering it.

## Labels

Where an artifact is illustrative, composite, or synthetic, it carries a label. Use plain, honest
wording:

> *Illustrative anonymized/composite case; not a client testimonial.*
> *All organizations, individuals, and figures in this example are fictional.*
> *Self-directed work; internal subject, not a client engagement.*

Never present a simulation as a client engagement. Never imply a commercial relationship that does not
exist. The label is not a formality — it is the thing that makes publication honest.

## Decision discipline

**Confidentiality terms override every default here.** Where an NDA or employment agreement is
stricter, it governs. Where the terms are unclear, that is a question for counsel, not for judgment.

**When a category cannot be treated, the artifact is not publishable.** Say so plainly and move on.
A partially sanitized artifact published anyway is worse than no portfolio.

**Aggregation risk is real.** Three individually safe artifacts can jointly identify a client. Assess
the batch as a batch, not only artifact by artifact.

## Output

1. **Batch basis** — artifacts assessed, confidentiality terms applied, intended surface, date.
2. **Per-artifact register** — the fifteen categories, treatments, replacements, tests, and results.
3. **Verdicts** — one per artifact, with required label.
4. **Aggregation check** — whether the cleared set, viewed together, re-identifies anything.
5. **Not-publishable list** — with the specific reason for each.

## QA pass — run before delivering

- All fifteen categories assessed for every artifact, including the `N/A` ones.
- Every clean-room test is answerable without knowledge of the source.
- Every test has been executed and its result recorded.
- Document metadata checked on every file, not just the visible content.
- Every link destination checked, not just the link text.
- Aggregation assessed across the batch.
- Every cleared artifact carries its required label.
