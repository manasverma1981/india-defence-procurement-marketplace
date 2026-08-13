# GeM (Government e-Marketplace) — Defence Buyer Reference

Primary sources: GFR 2017 Rule 149 (see the `gfr-procurement-rules`
skill for the exact current text), DPM 2025 Volume I Para 2.3.7/5.2 (see
the `dpm-revenue-procurement` skill), and six bundled official GeM
operational documents — a Technical Evaluator manual, a Transfer-of-Bid/
RA manual, a Purchase Requisition walkthrough, a Works-vs-Services
Office Memorandum, a DGCA drone-procurement advisory, and the July 2018
GeM Handbook (see `references/gem-operational-manuals.md` for the full
synthesis of all six). Some of these bundled documents cite older
thresholds (e.g. the Purchase Requisition walkthrough's ₹25,000/₹5,00,000
band, dated 2019) that pre-date subsequent GFR amendments — use the
current GFR-confirmed thresholds below, not any older figure found in a
bundled process manual, for anything value-related. The manuals remain
authoritative for registration/process-flow/feature detail, which is
independent of the rupee thresholds.

## What GeM is

Launched August 2016 — the online end-to-end procurement portal for
Central Government (and voluntarily, many State) Ministries/Departments/
PSUs/autonomous bodies, covering registration, cataloguing, ordering,
bidding, reverse auction, and payment (via PFMS). Originally hosted by
DGS&D; DGS&D's rate-contract role has since been superseded by the GeM
Special Purpose Vehicle structure.

## Legal basis — GFR 2017 Rule 149 (current, confirmed against primary text)

Procurement of common-use goods/services through GeM is **mandatory**
wherever the item is available on the platform. Current tiers (as
amended 10.07.2024, confirmed against both the GFR primary text and DPM
2025 Volume I):

| Tier | Threshold | Mode |
|---|---|---|
| (i) | Up to **₹50,000** | Direct purchase from any GeM supplier meeting quality/spec/delivery (no ceiling for automobiles) |
| (ii) | **₹50,000 – ₹10,00,000** | Lowest price among ≥3 different manufacturers/sellers on GeM ("L1" among comparables); online bidding/reverse auction tools optional |
| (iii) | **Above ₹10,00,000** | Mandatory online bidding or reverse auction on GeM |

GFR Rule 147's companion provision: Ministries/Departments retain full
procurement powers for goods/services NOT available on GeM. The
anti-splitting rule (Rule 149(viii)) explicitly bars dividing a demand
into smaller purchases to avoid L1-buying/bidding/RA or higher-authority
sanction.

## DPM 2025's GeM-first stance (defence-specific layer)

DPM 2025 Volume I (Para 2.3.7, 5.2) makes GeM the mandated first channel
for defence revenue procurement of anything listed on it. Key mechanics:

- A **GeMAR & PTS** (GeM Availability Report & Past Transaction Summary)
  is a mandatory prerequisite document to justify going outside GeM — its
  Unique ID must be furnished on the tender-publishing portal
- Buying outside GeM for a GeM-available item requires **Standing
  Committee on GeM (SCoGeM) + Defence Secretary** approval
- Non-GeM tendering (LTE/OTE/GTE/PAC/STE — see the `dpm-revenue-
  procurement` skill) applies only when GeM (including its Custom/BoQ
  bidding modules) can't fulfil the requirement

## DFPDS-2026's GeM provision (financial delegation layer)

DFPDS-2026 (see the `financial-power-checker` skill) treats GeM purchases
as **Rate-Contract indenting**, not a separately-delegated mode — a
CFA's normal Schedule/Sub-Schedule ceiling for that item category applies
to a GeM purchase order exactly as it would to conventional procurement.
The only GeM-specific text in DFPDS-2026 (Para 3.7 of its Guidelines)
authorises any CFA to act as a Direct Demanding Officer against Rate
Contracts concluded by GeM/MoD/Service HQ/Command HQ, and allows a lower
echelon to indent against a Rate Contract concluded by a higher echelon.
There is no GeM-specific rupee ceiling separate from the normal CFA
schedule.

## Registration and buyer workflow (from the bundled GeM Handbook / manuals)

- **Primary User**: nominated at HOD/Joint Secretary/equivalent level for
  the Ministry/Department/CPSU/Autonomous Body using the GeM portal
- **Secondary Users**: created by the Primary User with defined roles —
  Supervisor, Buyers, DDOs (Drawing & Disbursing Officers), Consignees,
  PAOs (Paying Authority Officers) — not below Section Officer/equivalent
  rank
- **Login credentials**: government users need a Class 3 Digital
  Signature Certificate and competent-authority authorisation; @gov.in
  and @nic.in email domains are auto-accepted, other domains need
  separate approval
- **Process flow**: Login as Buyer → select product → narrow search
  (administrative/financial/technical filters) → select and add to cart
  → enter DDO details/grant details/approval/block budget → demand number
  generated → DDO notified and approves → supplier notified, prepares
  e-invoice on dispatch → consignee generates Provisional Receipt
  Certificate (PRC) on receipt → Consignee Receipt-cum-Acceptance
  Certificate (CRAC) generated → payment via PFMS or PAO

## Practical highlights (from the bundled manuals, still generally applicable)

- Rates on GeM are dynamic; specifications are fixed by the buyer's
  filter selections
- e-Bidding bid validity: typically 15+15 days
- No Performance Bank Guarantee for direct purchases; a PBG (verify
  current figure against the live bid's Special/Additional Terms and
  Conditions) applies for e-bidding and reverse auction purchases
- MRP shown is inclusive of all taxes and delivery charges
- On-platform Technical Evaluator/Tender Committee workflow (up to 10
  evaluators, one Member Secretary) is available as GeM's structured
  substitute for offline technical bid evaluation — see
  `references/gem-operational-manuals.md` §3
- A bid/RA can be transferred between secondary buyers under the same
  HOD any time before award — see `references/gem-operational-manuals.md`
  §4
- Purchase Requisition lets a buyer solicit a fresh competitive quote
  (48-hour offer window, 10-day price lock, L1-only selection) instead of
  buying at listed catalogue price — see
  `references/gem-operational-manuals.md` §5
- Works vs Services vs Goods classification follows the Department of
  Expenditure's 13.01.2023 OM — see `references/gem-operational-manuals.md`
  §1
- Drone/UAS procurement on GeM has hard DGCA compliance gates (Type
  Certificate, registration/UIN, eGCA ID, import restrictions) — see
  `references/gem-operational-manuals.md` §2

## Preferences that affect award decisions

- **MSME/Udyam-registered sellers**: EMD exemption, tender-fee exemption,
  and MSE Purchase Preference (right to match L1 price if within 15% of
  L1) — see the `dpm-revenue-procurement` skill's Appendix C summary for
  the full MSME framework as applied in defence procurement
- **Public Procurement (Preference to Make in India) Order 2017
  (PPP-MII)**: local-content-based purchase preference applies on GeM —
  see the `dpm-revenue-procurement` skill's Appendix B summary for
  Class-I/Class-II mechanics

## Interaction with DAP 2020 / draft DAP 2026

- GeM is traditionally the channel for revenue/routine procurement, not
  capital acquisition under DAP 2020 (see the `dap-procedure-guide`
  skill)
- **Emerging precedent**: on 28 March 2026, the Indian Army signed its
  first-ever capital procurement contract via GeM — a ₹25.90 crore deal
  with JCB India for 93 telescopic handlers under the "Buy (Indian)"
  category, traditionally a DAP-governed capital route. Multiple
  independent press outlets reported this as expanding GeM's scope into
  non-combat capital equipment. No official MoD circular/SOP formalising
  "GeM for capital procurement" as general policy was found in research —
  treat this as a confirmed one-off precedent, not a settled rule, until
  further confirmed

## Answering guidance

When asked "what mode applies," compute against the GFR/DPM-confirmed
thresholds above (₹50,000 / ₹10,00,000), not the older training-deck
figures. When asked "must I use GeM," check GeM catalogue availability
first (the mandate only bites when the item is listed), then whether
going outside GeM would need GeMAR & PTS plus SCoGeM/Defence Secretary
sign-off. When asked "who approves this GeM purchase," route to the
`financial-power-checker` skill — GeM purchases follow the normal CFA
schedule, not a separate GeM-specific delegation.
