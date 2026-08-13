# Draft DAP 2026 — Verified Against Primary Text (Still Draft, Not Final)

Source: the actual official draft DAP 2026 documents, bundled in this
skill's `sources/` folder as `DRAFT-DAP-2026.pdf` (main procedure) and
`DRAFT-DAP-2026-Handbook-Guidelines-Annexures.pdf` (companion handbook).
The main draft's cover page requests stakeholder comments by 03.03.2026.
**Status as of the last check: still a consultation draft — always tell
the user to verify against mod.gov.in/ddpmod.gov.in whether it has since
been finalised before treating anything below as settled policy.**

Every claim below was checked directly against the bundled draft text
(not secondary press coverage) — page references are to `DRAFT-DAP-2026.pdf`
unless marked `[HB p.X]` for the Handbook.

## Structure — reshuffled, still 12 chapters

| Draft DAP 2026 chapter | Vs. DAP 2020 |
|---|---|
| I. Acquisition Categories, Planning, Indigenous Design and IC | adds "Indigenous Design" to the title |
| II. Acquisition Procedures for 'Buy' and 'Buy and Manufacture' Schemes | renamed from 'Buy'/'Buy and Make' |
| III. Procedure for 'Make' Categories | Make only — Innovation now split out |
| IV. Procedure for 'Innovation' Categories | **new standalone chapter** (was merged with Make in DAP 2020 Ch III) |
| V. Systems by DRDO/DPSU/Central Govt Research Orgs | was Ch IV; drops "OFB", adds "Central Govt Research Organisations" |
| VI. Fast Track Procedure | same slot |
| VII. **Low-Cost Capital Acquisition (LCCA)** | **entirely new chapter** |
| VIII. Other Capital Procurement Procedure (OCPP) | moved up from Ch X |
| IX. Strategic Partnerships Model | moved up from Ch VII |
| X. Procedure for Leasing | moved from Ch IX |
| XI. Procedure for Defence Ship Building | moved from Ch XII |
| XII. Contract Management | absorbs DAP 2020's separate "Standard Contract Document" (Ch VI) and "Post Contract Management" (Ch XI) chapters |

DAP 2020's standalone Chapter VIII ("Acquisition of Systems Products and
ICT Systems") is folded into Chapter II rather than kept separate. The
Preamble states this DAP covers **capital budget acquisitions only**
(revenue/sustainment is DPM 2025's domain — see `dpm-revenue-procurement`)
and that an **Aerospace Systems procedure is being developed separately**
to be added later.

## Categorisation — CONFIRMED, 5 → 4 categories, with a more precise IC mechanism than press reports suggested

1. Buy (Indian-IDDM)
2. **Buy (Indian) and Manufacture in India** — merges DAP 2020's separate
   "Buy (Indian)" and "Buy and Make (Indian)" into one category with a
   "Buy Component" and a "Manufacture Component." A standalone "Buy
   (Indian)" without a manufacture requirement no longer exists.
3. Buy (Global) and Manufacture in India
4. Buy (Global)

**Priority order** for Service HQ recommendation: Buy (Indian-IDDM) is
mandatory if ≥2 qualifying vendors exist, or single-vendor if the vendor
holds TRL 6–9 GoI-recognised certification → Buy (Indian) & Manufacture →
Buy (Global) & Manufacture → Buy (Global) (para 21.2, p.9–10).

### IC thresholds — a genuinely new two-stage gate, not a flat rewrite

| Category | IC at Trials (Prototype/EUT) | Overall IC by contract end |
|---|---|---|
| Buy (Indian-IDDM) | ≥30% | **≥60%** (up from DAP 2020's flat 50%) |
| Buy (Indian) & Manufacture in India | Nil | ≥60% (of the Manufacture portion) |
| Buy (Global) & Manufacture in India | Nil | ≥60% (of the Manufacture portion) |
| Buy (Global) | Nil | **Up to 30%** |

(para 27.4, p.18) This is a real change, not just a percentage bump — the
draft introduces a trial-stage IC checkpoint (30%) separate from the
final contract-completion checkpoint (60%), which DAP 2020 didn't have.
Also new: a flat-rate "material-in-India" floor requiring at least 50% of
overall IC to be in the form of India-manufactured material/components/
software (para 27.5.4), and a 10% IC-percentage discount for vendors
meeting the new Indigenous Design bar (para 27.5.3).

**Important nuance the press coverage missed**: for Buy (Global), the
draft's "up to 30%" appears to function as a category-wide IC ceiling
rather than DAP 2020's "Indian-vendor-only alternative to discharging
offsets" framing — this interacts with the offsets finding below.

## "Owned by India" — operationalised through an expanded Indigenous Design (ID) definition

The phrase itself appears only in the Preamble: *"the metric of success
is not just 'Made in India,' but 'Owned by India' ... shifting the focus
from Transfer of Technology ... to Co-Development and IP Ownership."*
(p.4) It's implemented via a substantially expanded ID definition
(Chapter I, paras 26–26.8, p.15–17), requiring demonstrated ownership of:

- design layouts, documents, drawings, detailed circuit diagrams, Gerber
  files, source code for main integration software/firmware, dev
  environments, essential libraries, test qualification reports
- for hardware: proprietary hardware documentation, semiconductor IC
  layout designs
- for platforms/systems: system-level designs, backbone architectures,
  performance-simulation capability, ability to specify/evaluate/
  substitute components, obsolescence management
- **Operational Rights**: unrestricted rights to manufacture, sell,
  support, modify, upgrade, develop next-gen versions, and export (with
  GoI approval), free of foreign-OEM dependence

Mechanics: acquired IP from a foreign entity can qualify as ID if full
ownership is transferred (mere licensing does not, except COTS software
licenses); ToT from an Indian design-owner can pass ID status to the
recipient. Mandatory for Buy (Indian-IDDM), Make-I, Make-II, iDEX, TDF,
and D&D categories. Verification by MoD/a nominated agency must complete
within 2 years of contract signing, at vendor premises. Incentives: up to
10% L1 credit score for main-system ID, up to 2% per sub-system/LRU,
cumulative cap 15% (requires registered IPR). Penalties for unproven
design ownership: EMD forfeiture, PWBG withheld, forfeiture if not proven
within 2 years.

## TRL (Technology Readiness Level) — CONFIRMED as a genuinely new gating mechanism

DAP 2020 had no TRL concept. The draft builds it in formally:

- Assessed per ISO 16290:2013 via NTRAF (National Technology Readiness
  Assessment Framework, Office of the Principal Scientific Advisor) or
  certified by NETRA (National Establishment for Technology Readiness
  Assessment)
- The Categorisation Matrix used to select acquisition category
  explicitly includes TRL/Manufacturing Readiness Level as a parameter
- **Hard TRL bands per category** (para 22, p.11–14): Buy (Indian-IDDM)
  TRL 5–9 (single-vendor allowed only at TRL 6–9 with GoI-recognised
  certification); Buy (Indian) & Manufacture and Buy (Global) &
  Manufacture: TRL 8–9; Make-I/Make-II and D&D: TRL 1–5
- A companion Manufacturing Readiness Level (MRL, per SAE AS6500),
  certifiable by the Quality Council of India, is also introduced [HB p.1]

## Delegation of Financial Powers — NO change proposed

Para 79 (p.41–42) explicitly re-cites the **existing** delegation (MoD
ID F.No.470/Dir(Acq)/07 dated 12 Sep 2007, last updated 19 Feb 2019) —
identical to DAP 2020's confirmed CFA bands (see the `financial-power-
checker` skill's `dap-capital-delegation.md`): ≤₹300cr CISC/Vice Chiefs/
DG ICG → ₹300–500cr Defence Secretary → ₹500–2,000cr Raksha Mantri →
₹2,000–3,000cr Finance Minister → beyond ₹3,000cr CCS. **The draft does
not propose changing these bands.**

A related but distinct AoN-according-authority threshold is restated
(para 9, p.7): SPB up to ₹300cr, DPB ₹300–500cr, DAC beyond ₹500cr — this
is the categorisation/AoN chain, not the post-negotiation expenditure-
sanction (CFA) chain; don't conflate the two when answering a "who
approves this" question.

## New acquisition routes

### Low-Cost Capital Acquisition (LCCA) — new Chapter VII, CONFIRMED precisely

- Purpose: small-quantity evaluation/exploitation buys of **indigenous**
  equipment ahead of bulk procurement
- **Cap: ₹75 crore per case, ₹2,000 crore aggregate annual ceiling**
  across all Services + Indian Coast Guard combined (para 2, p.81) —
  matches earlier press reporting exactly
- Restricted to Buy (Indian-IDDM) and Buy (Indian) & Manufacture in India
  only — foreign vendors excluded (para 6)
- Exempt from RFI, formal SQR, and full trials; run by an Empowered
  Committee; AoN valid 2 months; RFP-to-contract-signing target ~4 months
  from AoN
- Explicit compressed timeline (para 18, p.83): identification+AoN ≈
  T0+4 weeks, RFP through contract signing ≈ T0+26 weeks, deliveries
  within 9 months (+1 optional 2-month extension), post-exploitation SQR
  within 1 year, then bulk-procurement AoN a further 16 weeks —
  concept-to-bulk-order roughly **2 years** total
- A suo-moto/single-vendor proposal requires a 30-day open "challenge"
  window before award (para 4)

### Long-Term Bulk Acquisition (LTBA) — Chapter I para 19.1, mechanics in Chapter II paras 93–95 (p.44–45)

**No monetary cap is stated in the draft text** — earlier secondary
reporting conflating LTBA with LCCA's ₹75cr/₹2,000cr cap appears to be
incorrect; treat LTBA as uncapped in rupee terms as currently drafted.

Mechanics: multi-tranche procurement of high-tech, complex system-of-
systems equipment. The first AoN states the total requirement plus the
first-tranche quantity; full Field Evaluation Trials happen only in the
first tranche, competitively selecting L1/L2 vendors with quantity-
splitting; **subsequent tranches are restricted to those same L1/L2
vendors**, competing on price only (commercial bids only) with Limited
Validation Trials against upgraded SQRs; IC requirements can be
progressively raised tranche by tranche. This effectively locks in
vendors after the first tranche — a significant structural change to
competitive dynamics worth flagging explicitly to a user evaluating a
multi-tranche case.

## Trials — two distinct "two-stage" mechanisms, both newly formalised

1. **Two-stage Technical Evaluation (TEC)** (para 39.1, p.33): Stage I =
   vendor-selection-criteria compliance check; Stage II = detailed
   technical/SQR compliance comparison, only for Stage-I-qualified
   vendors.
2. **Two-stage Field Evaluation Trials (FET)** (para 44, p.34–35) — an
   *optional* mechanism approved via the AoN, not a default: Stage I =
   User Trials + mandatory limited technical trials, pre-contract. Stage
   II = remaining technical, Maintenance Evaluation Trial, EMI/EMC
   trials — conducted **on the L1/L2 vendor's equipment, post-contract-
   signing**. This is structurally significant: full technical
   certification can now happen after contract award for the winning
   vendor(s), not fully gate the award decision.

**New — vendor compensation for successful trials** (paras 20, 44): a
vendor that passes General Staff Evaluation may be compensated "up to
10% of per-unit cost of L1 or ₹10 crore, whichever is lesser," with the
Engineering Undertaking for Test (EUT) equipment returned to them. This
rewards successful/compliant trial participants — it is not a general
failure-compensation scheme, despite how some press coverage phrased it.

FET is explicitly not required for: GeM buys, COTS meeting IS/BIS
certification, ships/submarines/yard craft (no prototype available), and
first-time-built simulators (para 45). Repeat orders need no FET at all,
only a commercial RFP (para 24).

## Offsets — the biggest under-reported finding: appears to be effectively discontinued

This is not covered anywhere in prior secondary research on the draft,
and is significant enough to flag prominently to any user asking about
offsets on a draft-DAP-2026 case:

- The word "offset" appears in the main draft text only 3 times, and
  none establish a new offset policy, threshold, or multiplier. The only
  substantive mention is a transition clause: *"All ongoing offset
  contracts will continue to be governed under the DAP/DPP provisions as
  applicable at the time of the contract"* (para 36.6, p.25) — i.e.
  legacy obligations continue, but no clause creates new ones.
- DAP 2020, by contrast, has an explicit standalone offsets policy
  (₹2,000cr AoN threshold, 30% offset value — see `categorisation.md` in
  this same skill).
- The Handbook's Chapter II appendix index no longer lists a "Defence
  Offset Guidelines" appendix — DAP 2020's Appendix E (Offsets) slot is
  now labelled **"Guidelines for FET"** in the draft [HB p.63–64].
- Consistent with this, the new Buy (Global) "up to 30%" IC figure reads
  as a general category-wide ceiling rather than an "Indian-vendor-only,
  alternative-to-offsets" carve-out — suggesting mandatory IC may be
  functionally replacing the offset mechanism for Buy (Global).
- **However**, vestigial offset boilerplate (undertaking formats,
  technical/commercial offset templates, an "Appendix D — Terms and
  Conditions of Offsets (if applicable)") still exists inside the
  Standard RFP format and Standard Contract Document in the Handbook,
  with appendix lettering that's internally inconsistent with the
  Chapter II main index. This reads as unedited leftover DAP 2020
  template residue rather than deliberate policy.
- **Treat this as a genuinely open question, not settled either way** —
  tell the user this is worth specifically raising in stakeholder
  comments if it matters to their case, rather than asserting offsets
  are confirmed-continuing or confirmed-discontinued.

## Make / Innovation / iDEX / TDF changes

- **Make-I funding cap raised**: MoD support "up to 70% of prototype
  development cost **or a maximum of ₹400 crore per Development Agency**"
  (up from DAP 2020's ₹250 crore) — the Acquisition Wing may also
  designate platforms for 100% government funding
- New "graduation" pathway: successful iDEX/TDF projects can move
  directly into Make-I with a direct RFP to the winning Development
  Agency, skipping re-selection
- Innovation is now its own chapter (IV), structurally separated from
  Make (III)
- iDEX/TDF final-product procurement is explicitly routed through Buy
  (Indian-IDDM); Minimum Pilot Order Quantity targeted at "at least 10×
  the initial grant amount"; trials use "Single Stage Composite Trials"
  with up to two extra chances if the first attempt fails
- **"Deploy as Developed"** — a new methodology for software projects:
  lab validation + limited field deployment with iterative post-trial
  improvements, replacing traditional trials
- Prototypes not meeting 100% of the Preliminary SQR can still be
  procured with CFA approval

## Timeline — explicit end-to-end table in the Handbook (Appendix K to Chapter II)

RFI issue → SQR approval: 22 weeks → AoN: D+46 weeks → RFP: To+6 → bids:
To+18 → TEC report+approval: To+28 → FET (EUT submission to completion):
To+36→To+60 → FET report: To+62 → Staff Evaluation: To+66 → CNC report:
To+78 → CFA approval: To+86 → **contract signing: To+88** — total, RFI
to contract signing, roughly **D+134 weeks (~2.6 years)** for a standard
multi-vendor Buy case with full FET [HB p.102–104]. No explicit "X%
timeline reduction" claim is made in the Preamble beyond general language
about valuing "vertical velocity" and time. The concrete compression
evidence is LCCA's ~26-week AoN-to-signing path and LTBA's streamlined
(no-re-trial) subsequent tranches.

A tightened delay-escalation ladder is also new: Vice Chiefs review
delays exceeding 12 weeks (quarterly), DG(Acquisition) delays exceeding
24 weeks (half-yearly), Defence Secretary delays exceeding 1 year
(half-yearly) (para 102, p.44; [HB p.105]).

## Other new concepts worth flagging when relevant

- **Exportability** as a desirable QR for new-platform development, with
  two new certificates: "Fit for Indian Military Use" (DGQA-issued) and
  "Fit as per Vendor Certification" (tested against the vendor's own/
  export-tailored spec, issuable at an intermediate development stage),
  plus a "Certificate of Field Trial Outcome"
- **Civil-Military Fusion**: explicit institutionalisation of COTS
  drone-swarm/space-tech/cyber procurement with minimal customisation
- **Engines and semiconductor Fabs** made in India are to be mandatorily
  nominated as Buyer's Nominated Equipment, and such nominations are
  explicitly exempted from being treated as Single Vendor Cases
- **Indigenous Software mandate** for critical subsystems (Fire Control,
  Radars, Comms, Encryption) in Buy (Indian-IDDM)/Buy & Manufacture
  (Indian) cases — RFI determines whether indigenous software becomes
  mandatory; national cybersecurity standards, secure-by-design, and
  third-party audit required
- **Material Rewards regime**: graded rewards for indigenous "Military
  Materials" use — 5% (available but underused), 10% (cost-competitive),
  15% (validation-pending), each capped as a % of total order value
  (0.5%/0.75%/1.0% respectively) — separate from the IC reward stack
- **IC reward stack**: up to 15% of supplied-material cost for
  indigenous raw materials, up to 1%/component for indigenous
  manufacturing (max 10%), up to 2%/technology absorbed (max 10%),
  cumulative reward capped at 10% of Base Contract Price or ₹400 crore,
  whichever is lower
- **MSME reservation**: AoN value up to ₹100 crore reserved for MSMEs if
  ≥2 eligible MSME vendors exist
- **Vendor registration with MoD becomes a mandatory precondition** for
  RFP issuance
- **IC non-compliance default rule**: if a vendor fails to flow down IC
  definitions/verification obligations to the next manufacturing tier,
  that tier's contribution is presumed to have **zero IC**
- Explicit DAC approval required for any import case, irrespective of
  value (carried over/reaffirmed, matches DAP 2020's BPR Phase V change)

## How to use this in conversation

Give the current DAP 2020 answer first (from `categorisation.md` and the
`financial-power-checker` skill), clearly flagged as current and
operative, then mention the corresponding draft DAP 2026 position from
above as a heads-up — always labelled draft/proposed, never presented as
already binding. For offsets specifically, be upfront about the
ambiguity rather than picking a side.
