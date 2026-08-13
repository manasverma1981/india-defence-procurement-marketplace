# GeM Operational Manuals — Bundled Primary Sources

This file synthesises six official GeM operational documents bundled in
this skill's `sources/` folder. Unlike `gem-rules.md` (which covers the
GFR/DPM/DFPDS legal-and-financial layer), these are **process/how-to**
and **policy-clarification** documents straight from GeM/the Department
of Expenditure. Extraction note: three of these PDFs (`GeM-OM-Works-vs-
Services-Clarification.pdf`, `GeM-CEO-DO-Letter-Drone-Advisory.pdf`,
most of `GeM-Purchase-Requisition-Guide.pdf`) are scanned/screenshot
image PDFs with no text layer — content below was recovered via OCR, so
treat exact punctuation/formatting as approximate even though the
substance is reliable; read the bundled PDF directly (or view page images)
if a verbatim quote is needed.

## 1. Works vs Services vs Goods classification — Dept. of Expenditure OM (13.01.2023)

`sources/GeM-OM-Works-vs-Services-Clarification.pdf` — No.F.6/2/2023-PPD,
Ministry of Finance, Department of Expenditure, Procurement Policy
Division, issued to the GeM CEO to resolve buyer confusion on how to
classify certain procurements. This is a genuinely useful, frequently-
needed clarification:

- **Works**: construction, fabrication, repair, maintenance, overhaul,
  renovation, decoration, installation, erection, excavation, dredging,
  etc., of **civil assets** → procure as Works.
- **Goods**: a new product plus installation/commissioning/training/AMC/
  CMC bundled with the purchase → procure as Goods (the AMC/CMC riding on
  a new-product purchase does not convert it into a Services procurement).
- **Services**: repair, maintenance, overhaul, AMC/CMC, or similar work
  on **existing electrical or mechanical assets** → procure as Services.
- **Composite (Goods + Services) contracts**: classify by which value
  dominates — if goods value is substantial and the service is incidental,
  treat as Goods; if services value is significant and goods supply is
  incidental, treat as Services.
- The OM notes that in practice the procurement rules for Goods and
  Services are "almost the same," so the classification mainly matters
  for GeM's category/catalogue routing rather than creating materially
  different approval requirements.

**Practical use**: when a user asks "is this a Works or a Services case
on GeM" — e.g., AMC for an existing generator (Services, per rule c),
new generator + 3-year AMC bundled (Goods, per rule b), or repair of a
barrack building (Works, per rule a) — apply this OM directly.

## 2. Drone/UAS procurement compliance — DGCA D.O. letter (25 June 2026)

`sources/GeM-CEO-DO-Letter-Drone-Advisory.pdf` — a demi-official letter
from the Director General of Civil Aviation to the GeM CEO (D.O. No.
DGCA-31017/67/2025-DRONE-Dte), forwarding a formal advisory for
dissemination to GeM buyers/sellers. This is current and directly
relevant to any UAS/drone procurement, including for surveillance,
training, or non-combat defence-adjacent use:

- **Type Certification**: for UAS above Micro class (>250g including
  payload), only DGCA Type-Certified drones may be listed/procured on
  GeM, for the specific application the certificate covers. Buyers must
  check the DGCA website's UAS Models list before purchase.
- **Registration (UIN)**: responsibility rests with the manufacturer/
  Type Certificate Holder/DGFT-authorised importer; no procurement of an
  unregistered UAS. The UIN is engraved on a fireproof plate on the
  drone.
- **Ownership transfer**: any UIN/ownership transfer must go exclusively
  through Form D-3 on the eGCA platform, with sale/lease deed or invoice
  as supporting document.
- **eGCA ID**: both buyer and seller need a valid eGCA-issued digital ID
  as a registered drone operator/manufacturer before any transaction.
- **Model RPAS** (≤25kg, used for education/research/design/testing/
  recreation, VLOS only, UIN suffix "EX"): not advised for government
  procurement generally — these are exempted from type-certification but
  are meant for non-operational use.
- **Nano UAS** (≤250g): registration still mandatory even though type
  certification isn't required; strongly advised to avoid procuring
  foreign-origin/non-India-manufactured nano UAS (identified by UIN
  suffix "EX").
- **Imported drones**: import of CBU/CKD/SKD drones under HS Code 8806 is
  "Prohibited" under DGFT Notification No.54/2015-2020, with exceptions
  for R&D, Defence, and Security purposes; drone components import is
  "Free." Any imported drone procured must carry DGFT import
  authorisation (in consultation with the concerned line ministry).

**Practical use**: this is a hard compliance gate, not a preference — a
defence buyer procuring drones/UAS via GeM should verify DGCA Type
Certificate status and registration/eGCA compliance before proceeding,
and should treat "R&D/Defence/Security" as the narrow import exception
rather than a general licence to import.

## 3. Technical Evaluator role in Bid evaluation — User Manual v1.0

`sources/GeM-Technical-Evaluator-Manual.pdf` — describes GeM's Technical
Evaluator / Tender Committee feature for structured, on-platform
technical bid evaluation (as opposed to the older fully-offline
evaluation the manual notes GeM used to rely on):

- **Role creation**: only the HOD (Primary User) can create a Technical
  Evaluator role, for a new or existing secondary user within the same
  office zone.
- **Allowed role combinations**: Technical Evaluator + Buyer; + Consignee;
  + Buyer & Consignee; + PAO & DDO.
- **Disallowed combinations**: Technical Evaluator cannot be combined with
  HOD alone, PAO alone, or DDO alone (the system throws an error).
- **Evaluation methods** (buyer's choice per bid): **Self Evaluator**
  (buyer evaluates alone), or **Technical Evaluator/Tender Committee**
  (buyer assigns up to 10 registered Technical Evaluators, configurable
  team strength 2–10, plus one bid-specific **Member Secretary** who
  submits the final recommendation on the committee's behalf).
- **Evaluation flow**: Technical Evaluators log in, see Pending/
  Re-evaluation/Submission-Pending bid queues, review offered products
  and bidder documents, record a recommend/non-recommend verdict via
  "Verify Specification," and can see other evaluators' remarks. The
  Member Secretary reviews all evaluator recommendations, adds mandatory
  remarks (can attach MOM/reports), and does the Final Submission.
- **Re-evaluation**: triggered when a bidder raises a challenge/rejection
  representation; the original Technical Evaluator reviews and re-records
  remarks.

**Practical use**: when a user asks "how do I set up a Tender Committee
on GeM" or "who can be a Technical Evaluator," walk them through this
role-creation and evaluation-method flow — it is GeM's on-platform
substitute for a traditional offline Technical Evaluation Committee (TEC),
directly relevant to defence buyers used to DAP 2020/DPM 2025's TEC
process (see the `dap-procedure-guide` and `dpm-revenue-procurement`
skills for the offline TEC equivalents).

## 4. Transfer of Bid/RA — User Manual

`sources/GeM-Transfer-of-Bid-RA-Manual.pdf` — a feature allowing a bid or
Reverse Auction to be reassigned from one secondary buyer to another
within the same office zone/HOD, addressing the earlier limitation that
only the originating buyer could manage a bid to completion:

- **Who can transfer**: either the buyer who owns the bid/RA, or the HOD
  (who can transfer any bid/RA between secondary buyers under them).
- **Buyer-initiated transfer**: from Bids → List of Bids → "Transfer of
  Bid/RA," select the receiving buyer (by name/User ID), enter a transfer
  remark (50–500 characters, mandatory), confirm.
- **HOD-initiated transfer**: from the HOD dashboard's "Transfer of
  Bid/RA," enter the Bid/RA number to fetch its details, select the
  receiving secondary buyer, enter remarks, submit.
- **Timing constraint**: a bid/RA can be transferred at any stage
  **before it is awarded** — not after.
- **Audit trail**: "Bid/RA Transfer History" on the Bid Listing page shows
  date/time and details of any transfer that occurred for that bid.

**Practical use**: relevant for continuity when a buyer is transferred/on
leave mid-bid — a common real-world defence-establishment scenario given
postings and rotations.

## 5. Purchase Requisition for Products — buyer walkthrough (screenshots dated 2019)

`sources/GeM-Purchase-Requisition-Guide.pdf` — a screenshot-heavy
walkthrough of GeM's Purchase Requisition (PR) feature, which lets a
buyer solicit a **better price than the catalogue price** for a specific
need, rather than simply buying at listed price:

- **Mechanism**: buyer creates a Purchase Requisition against
  golden-parameter specifications; sellers/service providers have 48
  hours to submit price offers; offered prices are locked for the next
  10 days for the buyer to place an order; buyer can only select L1 among
  the offers (or, among multiple L1 offers, choose any one); if no offers
  come in, the buyer can fall back to buying the originally carted L1
  catalogue item.
- **⚠ Value band shown in this walkthrough is outdated**: the manual's
  own screenshots describe PR as usable "for L1 purchase (Compare and Buy
  between ₹25,000 and ₹5,00,000)" — this is an **older figure**, not
  consistent with the GFR/DPM-confirmed current Direct-Purchase/L1/Bid-RA
  tiers (₹50,000 / ₹10,00,000) in `gem-rules.md`. Treat the PR mechanism
  description as valid, but do NOT use this document's rupee figures —
  use the GFR-confirmed current tiers instead.
- **Order/contract flow shown**: once L1 is selected, the walkthrough
  shows a demand-number generation → financial-details entry (payment
  authority, admin-approval designation, financial-approval designation,
  IFA/competent-authority concurrence toggle, financial-approval document
  upload) → contract T&Cs acceptance (GTC, delivery terms, performance
  security, LD @ 0.5%/week capped 10% — note this differs slightly from
  the 0.5%/week capped-5%-then-10%-at-cancellation figure in DPM 2025;
  treat DPM 2025 as the more current/authoritative LD figure for defence
  cases, and this GTC snippet as GeM's generic commercial-terms default)
  → OTP verification → contract number generation → order placed.

**Practical use**: PR is a useful mechanism to explain when a buyer says
"the listed GeM price seems high, can I negotiate" — it formalises
getting a fresh, competitive price quote from multiple sellers without
leaving the GeM platform. Always correct the rupee band to the current
GFR-confirmed figures when citing it.

## 6. GeM Handbook (July 2018) — platform charter and organisational design

`sources/GeM-Handbook.pdf` — GeM SPV's foundational policy document,
useful for "what is GeM and why does it exist" context rather than
current transactional rules (it pre-dates several rounds of threshold
revisions):

- **Legal basis at launch**: GFR Rule 141-A (2005), superseded by GFR
  Rule 149 (2017); an OM on GeM payment timelines (20 Sep 2016); an entry
  in the Government of India (Allocation of Business) Rules, 1961 (9 Dec
  2016) formally tasking a body with "Development, operation and
  maintenance of National Public Procurement Portal — Government e
  Marketplace"; a Cabinet Note (7 Apr 2017) establishing the GeM Special
  Purpose Vehicle (GeM SPV), a Section 8 non-profit company under the
  Ministry of Commerce.
- **GeM Charter** (8 commitments): end-to-end contactless/cashless/
  paperless procurement; transparency and efficiency; trust-based system
  with minimal manual intervention; decision support for value-for-money
  (buyer/seller ratings, price-reasonability tools, demand forecasting);
  robust audit trail; inclusiveness supporting preferential-market-access
  policies (MSEs, startups, local businesses); monthly public scoreboard
  (GMV, buyer/seller counts, category counts, on-time delivery/payment %,
  savings %, unfulfilled/cancelled orders, disputes) reported up to the
  Cabinet Secretary and Commerce Secretary; active stakeholder
  collaboration (annual procurement plans, spec-setting, process review
  via Standing Committees).
- **Three buying modes confirmed** (matches the GFR/DPM current
  structure, though this handbook doesn't give current rupee figures):
  Direct Purchase (low-value, any seller meeting spec), Direct Purchase
  with L1 (mid-value, comparison across ≥3 manufacturers/OEMs and ≥3
  sellers, L1 selected), e-Bid/Reverse Auction (system-driven evaluation,
  buyer may override with documented justification; offline QCBS
  evaluation permitted for consultant/project hiring, with offline steps
  captured on-platform). GeM reserves the right to set/revise the
  transaction-value thresholds for each mode per GFR/Ministry of Finance
  guidance from time to time — i.e., the ₹50,000/₹10,00,000 figures in
  `gem-rules.md` are exactly this kind of periodically-revised threshold,
  not a fixed statutory figure.
- **Proprietary Article Certificate (PAC) buying**: buyers can select a
  specific make/model from a specific seller on a proprietary basis, via
  Direct Purchase or bidding/RA above the threshold — cross-reference the
  `dpm-revenue-procurement` skill's PAC/single-vendor justification
  requirements for the offline single-tender-equivalent controls.
  Demand Aggregation (centralising bids across buying teams/states for
  scale pricing) and Bunching/Bundling (multiple goods via one seller, or
  goods+related services together) are supported platform features.
  Annual Procurement Plan submission (GFR Rule 149(vi)) and the
  anti-demand-splitting rule (GFR Rule 149(viii), explicitly reiterated
  here) are both buyer obligations under the Handbook, consistent with
  `gem-rules.md`.
- **Price reasonability**: responsibility sits with the buyer; Last
  Purchase Price should be used as a reference; buyers must report
  anomalies to GeM SPV; using GeM-discovered prices to negotiate an
  **offline** contract outside GeM is explicitly barred.

**Practical use**: cite this for "why does GeM exist / what's its
governance structure" questions, or to explain that GeM's rupee
thresholds are a platform-configurable parameter tied to GFR revisions,
not a fixed number in the Handbook itself — always defer to the current
GFR/DPM-confirmed figures in `gem-rules.md` for actual thresholds.

## Cross-document notes on currency

Three of these six documents carry visible date/version signals worth
surfacing to the user when relevant: the Purchase Requisition walkthrough
shows 2019 screenshots with a since-superseded rupee band; the GeM
Handbook is dated July 2018 (pre-dates multiple threshold revisions and
the DPM 2025/DFPDS-2026 defence-specific overlay); the Technical
Evaluator and Transfer-of-Bid/RA manuals are undated but describe
features, not thresholds, so they're less exposed to staleness. The DGCA
drone advisory (25 June 2026) and the Works/Services OM (13 Jan 2023) are
the most current and can be treated as live guidance.
