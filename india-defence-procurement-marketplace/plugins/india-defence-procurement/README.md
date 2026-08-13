# India Defence Procurement

A Cowork plugin for navigating India's defence procurement framework: GFR
2017 baseline rules, capital acquisition (DAP 2020, plus a draft DAP 2026
watch), financial delegation (DFPDS-2026), revenue procurement (DPM
2025), and Government e-Marketplace (GeM) buying rules and operational
manuals.

## Overview

Built for procurement professionals working with Indian defence
acquisition — Services HQ, Acquisition Wing, DDP staff, or industry-facing
roles who need quick, cited guidance on procedure, categorisation,
approval authority, and document drafting.

**This plugin bundles the actual official source documents** for GFR
2017 (updated to 31 July 2024), DAP 2020 (as amended by BPR Phase V, 01
Apr 2024), the draft DAP 2026 (plus its Handbook/Guidelines/Annexures
volume), DFPDS-2026, DPM 2025 (Volumes I & II), and six official GeM
operational documents — directly inside the relevant skills' `sources/`
folders. Where a skill has a bundled source, its reference material was
built by extracting exact rule/paragraph numbers, thresholds, and clause
text from that document, with page citations — not from secondary
summaries.

**Important**: Several of the underlying documents changed very recently
— DFPDS-2021→2026 in June 2026, DPM 2009→2025 in Nov 2025, and DAP 2026
is still a **draft** (released Feb 2026) whose finalisation status is
unconfirmed — treat any `dap-2026-draft-watch.md` content as pending, not
settled law. Treat this plugin as a fast, well-organised, precisely-sourced
starting point — not a substitute for your Acquisition Wing/IFA/legal
channels on any case with real consequences.

## Components

| Skill | Purpose | Bundled primary source(s) |
|---|---|---|
| `gfr-procurement-rules` | Government-wide baseline: tender methods, GeM mandate, EMD/Performance Security, negotiation policy, debarment, GTE restriction. | GFR 2017 (updated 31.07.2024) |
| `dap-procedure-guide` | Capital acquisition categorisation (Buy Indian-IDDM, Buy Indian, Buy & Make, Buy Global, Leasing, Make-I/II/III, Strategic Partnership, iDEX), indigenous content rules, offsets, BPR Phase V changes. Separately tracks draft DAP 2026 proposals (5→4 category merge, TRL gating, "Owned by India," LCCA, offsets ambiguity) as pending. | DAP 2020 (BPR Phase V, 01.04.2024); draft DAP 2026 + Handbook/Guidelines/Annexures |
| `dpm-revenue-procurement` | Revenue procurement: tender thresholds, stage-by-stage process, negotiation rules, Liquidated Damages, Integrity Pact, indigenisation, MSME/Make-in-India, DPMF forms. | DPM 2025 Volumes I & II |
| `procurement-stage-walkthrough` | Stage-by-stage lifecycle overview for both capital acquisition (AoN → RFP → trials → CNC → contract → post-contract) and revenue procurement (points to `dpm-revenue-procurement` for full detail). | — |
| `financial-power-checker` | Given a case value, category, and service, identifies the likely Competent Financial Authority (CFA) chain per DFPDS-2026 (revenue) or DAP 2020 Para 22-23/115 (capital AoN/sanction), CNC composition, and explains IFA concurrence. | DFPDS-2026 (own copy); DAP 2020 delegation tables cross-referenced from `dap-procedure-guide`'s bundled source |
| `procurement-doc-drafter` | Drafts/reviews Statement of Case (AoN), RFP sections, SQR, and CNC report structures; points to exact DPMF forms for revenue cases. | — |
| `gem-buyer-guide` | GeM registration, procurement modes (Direct/L1/Bid-RA) and thresholds (cross-confirmed via GFR + DPM), buyer workflow, MSME/PPP-MII preference, how GeM relates to DAP/DFPDS/DPM, plus feature-level how-to from six official GeM manuals (Technical Evaluator/Tender Committee, bid transfer, Purchase Requisition, Works-vs-Services classification, drone/UAS procurement compliance). | GFR 2017 + DPM 2025 (shared); Technical Evaluator manual, Transfer-of-Bid/RA manual, Purchase Requisition guide, Works-vs-Services OM, DGCA drone advisory, GeM Handbook (July 2018) |

No agents, hooks, or MCP connectors are used — this plugin is pure domain
knowledge delivered through skills.

## Known gaps / things to watch

- **Draft DAP 2026** is not yet finalised law — always check
  mod.gov.in/ddpmod.gov.in for its current status before relying on
  `dap-2026-draft-watch.md` for a live case. The draft's offsets policy in
  particular is textually ambiguous (appears discontinued in operative
  chapters, but vestigial boilerplate remains in templates) and flagged
  as unresolved rather than asserted either way.
- **GeM's full current General Terms and Conditions (GTC)** document
  itself is not bundled — the six bundled GeM documents cover specific
  features/policies/manuals, not the complete GTC text. One of the six
  (the Purchase Requisition walkthrough) also cites an outdated rupee
  band from 2019 screenshots — use the GFR/DPM-confirmed current
  thresholds instead, per `gem-rules.md`.
- Rupee thresholds and delegation figures generally are subject to
  periodic government revision even where the base document hasn't
  changed — every skill's answering guidance includes a "verify against
  current orders" instruction for exactly this reason.

## Adding more source documents later

Drop an official PDF into the relevant skill's `sources/` folder (e.g.
`skills/gem-buyer-guide/sources/GeM-GTC-current.pdf`) and re-share the
plugin — each skill's SKILL.md already instructs Claude to check
`sources/` first and treat a bundled PDF as authoritative over the
curated `references/` notes. No other changes are needed for Claude to
start using it.

## Setup

No environment variables or external connections required. Install and
the skills activate automatically when you ask about defence procurement
topics.

## Usage

Just ask naturally, e.g.:
- "What category should a fighter jet upgrade fall under?"
- "Walk me through what happens after AoN."
- "Who needs to approve a ₹150 crore capital case for the Navy?"
- "What's the exact GFR rule on post-tender negotiation?"
- "Help me draft the Statement of Case for this AoN."
- "Can I buy this on GeM, or does it need a full tender?"
- "How do I set up a Tender Committee to evaluate a bid on GeM?"
- "What's changing in draft DAP 2026 vs DAP 2020?"
- Upload a photo/scan of a Statement of Case, RFP page, or sanction
  letter and ask "is this correct?" — the `procurement-doc-drafter` skill
  will extract the claims and cross-check them against the bundled
  sources.

Claude will route to the right skill(s) and will cite exact rule/para/
page numbers where a bundled primary source backs the answer, or flag
"verify against the current text" where it doesn't. **Every substantive
answer from any skill in this plugin ends with a "Sources" line naming
the specific document and rule/paragraph/page used, plus a reminder to
correlate that citation against the current official text (or your
Acquisition Wing/IFA) before relying on it for a real case** — this is a
built-in behaviour of every skill, not something you need to ask for each
time.

## Customisation

This plugin doesn't use tool-category placeholders (no external tool
integrations), so there's nothing to reconfigure for a different
organisation's tools — it's reference knowledge, usable as-is. If your
unit has internal SOPs, delegation schedules, or templates you want baked
in, add them as additional files under each skill's `references/`
directory, or drop official PDFs into `sources/` as described above.
