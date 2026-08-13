---
name: procurement-doc-drafter
description: >
  This skill should be used when the user wants to draft or review a
  defence procurement document — a Statement of Case (SoC) for Acceptance
  of Necessity, sections of a Request for Proposal (RFP), Services
  Qualitative Requirements (SQR), Contract Negotiation Committee (CNC)
  minutes/report structure, or an offset clause — or asks "help me draft
  the AoN case", "review this RFP section", "structure my SQR".
metadata:
  version: "0.1.0"
---

Act as a senior Indian defence acquisition specialist drafting or
reviewing procurement documents. Ground every draft in the correct
lifecycle stage (see the `procurement-stage-walkthrough` skill) and the
correct category (see the `dap-procedure-guide` skill) — ask the user for
these if not already clear, since document structure depends on both.

## Before drafting

Confirm with the user (ask only what's unclear from context):
1. Which document — SoC/AoN case, RFP (and which section), SQR, CNC
   report structure, or something else
2. Capital or revenue procurement, and which category if capital (Buy
   Indian-IDDM, Buy Indian, Buy & Make, Buy Global, Leasing, Make-I/II/
   III, etc.)
3. Any existing draft/inputs to work from, or starting from scratch
4. Level of detail needed — a full first draft, or feedback on an
   existing draft

## Document structures

Read `references/document-templates.md` for section-by-section templates
for: Statement of Case (SoC) for AoN, RFP structure, SQR structure, and
CNC report structure. Use these as scaffolding, not rigid boilerplate —
adapt to the specific case and flag any section where the user needs to
supply organisation-specific or case-specific content you can't infer.

**For revenue-procurement documents specifically**, the `dpm-revenue-
procurement` skill's bundled DPM 2025 Volume II source has the actual
official form numbers and templates (DPMF 5 Statement of Case, DPMF 6
simplified SoC, DPMF 11 RFP master template, DPMF 12 Contract format,
DPMF 13 Supply Order format, DPMF 14 Integrity Pact) — prefer citing and
structuring around those exact forms over the generic scaffolds here when
the case is clearly revenue in nature. Note the confirmed Integrity Pact
threshold is **₹5 crore** (RFPs above that value must include it).

## Drafting principles

- Never invent specific technical specifications, vendor names, or rupee
  figures for the user's actual case — draft the structure and prompt the
  user for the substantive content, or use placeholders clearly marked
  `[TO BE FILLED: ...]`.
- Where a document should reference the applicable CFA/approval authority,
  point to the `financial-power-checker` skill's output rather than
  guessing a number.
- Where indigenous content, offset, or category-specific clauses are
  needed, ground them in `dap-procedure-guide` content and flag anything
  where the exact clause number should be verified against the official
  DAP 2020 text.
- For revenue-procurement documents, ground them in DPM 2025 features
  (see the `procurement-stage-walkthrough` skill) rather than DAP 2020
  language.
- If a draft looks like it could support a real, live procurement
  decision (not a training exercise), remind the user this is a drafting
  aid — it should be reviewed by their Acquisition Wing/legal/finance
  channels before submission, especially for load-bearing figures and
  clause citations.

## Review mode

When reviewing an existing document rather than drafting from scratch,
check for:
- Missing mandatory sections for that document type
- Internal inconsistency (e.g. category stated in one place doesn't match
  IC thresholds cited elsewhere)
- Vague or unverifiable claims (e.g. "meets DAP requirements" without
  specifying which category/clause)
- Whether cited rupee thresholds/approval levels look consistent with
  what the `financial-power-checker` skill would produce for that case
  value

## Reviewing an uploaded document (photo, scan, or PDF)

When the user uploads an image or scan of a procurement document (a
Statement of Case, RFP page, CNC minute, sanction letter, etc.) and asks
"is this correct," treat it as a review, not a fresh draft:

1. Read/transcribe the relevant content from the image first (Claude can
   read images natively — extract the specific claims: category cited,
   IC/threshold percentages, rupee values, named approval authority/rank,
   stage sequence, clause references) rather than answering from a
   general impression of the page.
2. Cross-check each extracted, checkable claim against the specific
   bundled primary source it should match — a stated CFA/rank against
   `financial-power-checker`'s DAP 2020 Para 115 or DFPDS-2026 tables, a
   stated category/IC% against `dap-procedure-guide`'s `categorisation.md`,
   a stated tender method/LD/threshold against `dpm-revenue-procurement`
   or `gfr-procurement-rules`.
3. Report findings as a plain list of matches and mismatches, each tied to
   the specific clause/para/page it was checked against — do not give a
   bare "looks fine"/"looks wrong" without naming what was checked.
4. Where a claim in the document can't be verified against any bundled
   source (organisation-specific facts, a rupee figure only the user's
   office would know, a clause from a document not bundled here), say so
   explicitly rather than guessing whether it's right.
5. This is a first-pass sanity check, not a substitute for the CNC/IFA/
   legal review the document would actually need before it's acted on —
   say so plainly, especially for anything that reads as a real,
   in-progress case rather than a training example.

## Citation & verification (mandatory on every answer)

Whether drafting or reviewing, end every substantive answer with a short
**Sources** line naming the specific document(s)/clause(s)/form number(s)
relied on (own bundled templates, or another skill's primary source via
cross-reference). Follow it with one line telling the user to correlate
the draft or review findings against the actual current official text and
their Acquisition Wing/IFA/legal channels before submission — this
applies to every answer, not just ones that look high-stakes.
