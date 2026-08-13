# GFR 2017 — Procurement Rules (Exact Extraction)

Source: official GFR 2017 text, consolidated/updated to 31 July 2024
(Department of Expenditure, Ministry of Finance) — bundled in this skill's
`sources/` folder as `GFR-2017-updated-31-07-2024.pdf`. Page numbers below
refer to that PDF. GFR is republished roughly every 6 months incorporating
new Office Memoranda — check for a newer bundled PDF or the current
doe.gov.in text before treating a figure as certainly still current.

## Chapter/rule map

| Chapter | Title | Rules | Pages |
|---|---|---|---|
| 1 | Introduction | 1–6 | 1–3 |
| 2 | General System of Financial Management | 7–41 | 4–9 |
| 3 | Budget Formulation and Implementation | 42–70 | 10–17 |
| 4 | Government Accounts | 71–129 | 18–29 |
| 5 | Works | 130–141 | 30–33 |
| **6** | **Procurement of Goods and Services** | **142–206** | **33–51** |
| 7 | Inventory Management | 207–223 | 52–57 |
| 8 | Contract Management | 224–227A | 58–62 |
| 9 | Grants-in-Aid and Loans | 228–263 | 63–80 |
| 10 | Externally Aided Projects | 264–274 | 81–84 |
| 11 | Government Guarantees | 275–283 | 85–89 |
| 12 | Miscellaneous Subjects | 284–324 | 90–91 |

Chapter 6 subdivides into Procurement of Goods (142–176), Consulting
Services (177–196), and Outsourcing/Non-Consulting Services (197–206).

## Core procurement rules (Chapter 6)

**Rule 142** (p.33) — scope: procurement rules bind all Ministries/
Departments.

**Rule 143** (p.33) — "goods" includes articles, materials, commodities,
livestock, furniture, machinery, equipment, vehicles, software, IP, and
incidental services (transport, insurance, installation, training,
maintenance); excludes library books/publications.

**Rule 144 — Fundamental principles of public buying** (p.33–34):
> "Every authority delegated with the financial powers of procuring goods
> in public interest shall have the responsibility and accountability to
> bring efficiency, economy, and transparency in matters relating to
> public procurement and for fair and equitable treatment of suppliers
> and promotion of competition."

- (i)–(iii): specifications must be objective/functional/generic, no
  brand-name bias, based on national/international standards
- (viii): full procurement-cycle schedule must be published with the
  tender
- **(ix): Annual Procurement Plan** — every Ministry/Department must
  prepare one before the year starts and publish it on their website
- (x) (inserted 23.02.2023): Department of Expenditure may restrict
  procurement from bidders of/linked to specific countries on grounds of
  "defence of India" or national security

**Rule 145** (p.34) — competent purchasing authorities: any authority
competent to incur expenditure per the Delegation of Financial Powers
Rules (for defence, that's DFPDS-2026 — see the `financial-power-checker`
skill).

**Rule 146** (p.34) — the defence carve-out:
> "Procurement of goods required on mobilisation and/or during the
> continuance of Military operations shall be regulated by special rules
> and orders issued by the Government on this behalf from time to time."

This is the textual basis for DPM 2025/DAP 2020 existing as separate
defence-specific instruments.

**Rule 147** (p.34) — Ministries/Departments have full powers to procure
goods/services NOT available on GeM; goods/services available on GeM
must be procured through GeM per Rule 149.

**Rule 148** — deleted.

**Rule 149 — Government e-Marketplace (GeM)** (p.34–35), thresholds as
amended 10.07.2024:

| Tier | Threshold | Mode |
|---|---|---|
| (i) | Up to **₹50,000** | Direct purchase from any GeM supplier meeting quality/spec/delivery (no ceiling for automobiles) |
| (ii) | **₹50,000 – ₹10,00,000** | Lowest price among ≥3 different manufacturers/sellers on GeM ("L1" among comparables); online bidding/RA optional |
| (iii) | **Above ₹10,00,000** | Mandatory online bidding or reverse auction on GeM |

- (v) these ceilings apply only to GeM purchases
- (vi) Ministries must post their Annual Procurement Plan on GeM within
  30 days of Budget approval
- (vii) GeM Business Analytics tools used to check price reasonableness
- (viii) anti-splitting rule: a demand "shall not be divided into small
  quantities to make piecemeal purchases to avoid procurement through
  L-1 Buying/bidding/reverse auction on GeM or the necessity of obtaining
  the sanction of higher authorities"

**Rule 150** (p.35) — registration of suppliers for goods/services not on
GeM; registration validity 1–3 years.

**Rule 151 — Debarment from bidding** (p.35–36):
- (i) mandatory debarment on conviction under the Prevention of Corruption
  Act 1988, or for causing loss of life/property/public-health harm in
  executing a public contract
- **(ii) general debarment period: not exceeding 3 years**, maintained by
  DoE and displayed on CPPP
- **(iii) procuring-entity-level debarment for a Code of Integrity
  breach: not exceeding 2 years**
- (iv) reasonable opportunity to represent required before debarment

**Rule 152** (p.36) — enlistment of Indian agents for foreign principals.

**Rule 153** (p.36–37) — reserved items/purchase preference: Khadi (KVIC)
reservation, ≥20% of textile procurement from KVIC/Handloom Clusters,
MSME procurement policy under the MSMED Act 2006 Sec. 11, and Central
Government authority to notify mandatory local-content preference
(Make-in-India linkage — see the `dpm-revenue-procurement` skill for how
this is operationalised via the PPP-MII Order).

**Rule 154 — Purchase without quotation** (p.36):
> "Purchase of goods upto the value of ₹50,000 only on each occasion may
> be made without inviting quotations or bids," on a personal-satisfaction
> certificate. **Enhanced to ₹1,00,000 for Scientific Ministries/
> Departments** (DST, DBT, DSIR, DAE, Dept. of Space, MoES, **DRDO**,
> ICAR, DHR/ICMR, PG/doctoral research institutes) per OM dated
> 20.05.2024 — flag this DRDO carve-out when relevant.

**Rule 155 — Local Purchase Committee** (p.36–37):
> Goods costing **above ₹50,000 up to ₹5,00,000** on each occasion may be
> purchased on the recommendation of a 3-member Local Purchase Committee
> (only if the item isn't available on GeM). **Enhanced band ₹1,00,000–
> ₹10,00,000 for the same Scientific Ministries/Departments incl. DRDO.**

**Rule 157** (p.37) — a second, general anti-splitting clause (near-
identical to 149(viii)) applicable outside GeM.

**Rule 158 — Methods of obtaining bids** (p.37): (i) Advertised Tender
Enquiry, (ii) Limited Tender Enquiry, (iii) Two-Stage Bidding, (iv) Single
Tender Enquiry, (v) Electronic Reverse Auctions. Note: the source text
cross-references "powers referred to in Rule 140 above," which appears to
be an uncorrected drafting artifact (Rule 140 concerns Works Review
Committees, not procurement powers) — likely meant Rule 145/147; flag
this if a question turns on that specific cross-reference.

**Rule 159 — E-Publishing** (p.37) — mandatory publication of tender
enquiries/corrigenda/awards on CPPP; exemption only for national-security
confidentiality with Secretary + Financial Adviser approval.

**Rule 160 — E-Procurement** (p.37–38):
> "It is mandatory for Ministries/Departments to receive all bids through
> e-procurement portals in respect of all procurements."
Exemptions for national-security/strategic confidentiality (Secretary +
FA approval) and tenders floated by Indian Missions Abroad.

**Rule 161 — Advertised Tender Enquiry** (p.38–39):
- (i) threshold: **₹50 lakh and above** — advertised on GeM + CPPP
- **(iv)(b) — Global Tender Enquiry (GTE) restriction**:
  > "No Global Tender Enquiry (GTE) ... shall be invited for tenders up
  > to ₹200 crore or such limit as may be prescribed by the Department of
  > Expenditure from time to time. Provided that for tenders below such
  > limit, in exceptional cases, [the procuring entity] may record its
  > detailed justification and seek prior approval for relaxation ...
  > from the Competent Authority specified by the Department of
  > Expenditure."
  This is the Atmanirbhar/Make-in-India protection mechanism — highly
  relevant to large defence revenue cases (see the `dpm-revenue-
  procurement` skill, which applies the same ₹200 crore threshold).
- (vi) minimum bid submission time: 3 weeks (4 weeks if foreign bids
  contemplated)

**Rule 162 — Limited Tender Enquiry** (p.39):
- (i) threshold: **up to ₹50 lakh**; sent to more than 3 registered
  suppliers; also published on GeM/CPPP
- (iii) may be used above ₹50 lakh in exceptional circumstances: urgency,
  recorded public-interest reasons, or known/limited sources of supply

**Rule 163 — Two Bid System** (p.39): simultaneous, separately-sealed
technical and financial bids for high-value complex procurement;
technical bids opened/evaluated first, financial bids of only
technically-qualified bidders opened at stage two.

**Rule 164 — Two-Stage Bidding** (p.39–40): distinct from Rule 163; for
cases where specifications can't be fully fixed upfront (rapid tech
change, R&D contracts, need for detailed survey/risk assessment) — a
no-price first stage followed by discussion/revision, then a priced
second stage.

**Rule 165** (p.40) — late bids not to be considered.

**Rule 166 — Single Tender Enquiry** (p.40–41): sole manufacturer,
emergency, or standardisation of spares/equipment — requires a
Proprietary Article Certificate.

**Rule 167** (p.41) — Electronic Reverse Auction definition/conditions.

**Rule 168** (p.41) — standard bidding document contents (7 chapters,
Instructions to Bidders through Standard Forms).

**Rule 169** (p.41–42) — maintenance contracts.

**Rule 170 — Bid Security (EMD)** (p.42):
> "Amount of bid security should ordinarily range between two percent to
> five percent (2%–5%) of the estimated value of the goods to be
> procured."
Exempt: MSEs, CPO/Ministry-registered suppliers, DPIIT-recognised
Startups. Valid 45 days beyond final bid validity. A Bid Securing
Declaration may substitute a monetary EMD.

**Rule 171 — Performance Security** (p.42–43):
> "Performance Security, in respect of procurement only of Goods/
> Consultancy Services/Non Consultancy Services, should be for an amount
> of three to five per cent (3–5%)" of contract value.
For **Works**: performance security plus security deposit/retention
money continues at **3%–10%**. Valid 60 days beyond completion of all
contractual obligations including warranty.

**Rule 172** (p.42–43) — advance payment caps: 30% (private firms), 40%
(State/Central Govt agency or PSU), or 6 months' value for maintenance
contracts.

**Rule 173 — Transparency, competition, fairness** (p.43–46), the longest
operative rule:
- **(xiv) Negotiation policy**:
  > "Negotiation with bidders after bid opening must be severely
  > discouraged. However, in exceptional circumstances where price
  > negotiation against an ad-hoc procurement is necessary due to some
  > unavoidable circumstances, the same may be resorted to only with the
  > lowest evaluated responsive bidder."
- (xvi) award to the lowest evaluated responsive, eligible, qualified
  bidder (L1)
- (xix)–(xxi) rejecting all bids justified only for lack of competition,
  non-responsiveness, price above estimate, or no qualifying technical
  proposal; a single valid, properly-advertised bid at a reasonable price
  can still be treated as adequate competition
- (xxii) Purchase Committee members must not be in a reporting
  relationship to each other where procurement value exceeds ₹50 lakh

**Rule 174** (p.46) — efficiency/economy/accountability: prescribed time
frames, delegation of purchasing powers, contracts placed within bid
validity.

**Rule 175 — Code of Integrity** (p.46–47): prohibits bribery,
misrepresentation, collusion/bid-rigging, misuse of information, improper
financial dealings, coercion, obstruction of audit, false declarations;
requires conflict-of-interest disclosure and disclosure of prior
transgressions (3-year lookback).

**Rule 176** (p.47) — buy-back offer provisions.

## Consulting Services (Rules 177–196, p.47–50)

- **Rule 183**: informal-enquiry sourcing threshold up to ₹50 lakh; EOI
  publication on GeM/CPPP required above ₹50 lakh
- Rule 184: shortlist of at least 3 consultants
- Rules 185–187: Terms of Reference, RFP, Two-Bid system (technical and
  financial sealed separately)
- Rules 192–194: Quality and Cost Based Selection (QCBS, technical
  weightage capped at 80%, e.g. 70:30/60:40/50:50 splits), Least Cost
  System (LCS), Single Source Selection/nomination

## Non-Consulting/Outsourced Services (Rules 197–206, p.50–51)

- Rule 201: limited tender (>3 contractors) up to ₹50 lakh; advertised
  (GeM/CPPP) above ₹50 lakh
- Rule 204: procurement by nomination in exceptional cases, in
  consultation with the Financial Adviser
- Rule 206: gaps default back to the Rules 142–176 goods rules

## Works Procurement (Chapter 5, Rules 130–141, p.30–33)

Distinct from goods/services procurement:

- Rule 130: definitions (Original/Minor/Repair works)
- **Rule 133(1)**: a Ministry may directly execute repair works up to
  ₹60 lakh
- **Rule 133(2)/(3)**: repair works above ₹60 lakh, and original/minor
  works of any value, must go through Public Works Organisations (CPWD,
  State PWD, **MES**, BRO) or PSUs — the rule text explicitly lists
  "construction wings of Ministries of Railways, **Defence**, Environment
  & Forests..." among these
- Note to 133(3): Scientific Ministries/Departments (incl. **DRDO**) may
  assign repair works up to **₹5 crore** on nomination basis (special
  provision, valid to 31.03.2025 at last update, subject to DoE review)
- **Rule 139(iv)/(v)**: open tenders for works costing ₹10 lakh–₹60 lakh;
  limited tenders below ₹10 lakh (the advertised-tender threshold above
  ₹60 lakh isn't separately restated here — Rule 144/161 general
  procurement rules appear to govern by cross-reference for larger works;
  this isn't spelled out verbatim in Chapter 5, so check DAP/DPM works
  provisions rather than assuming a GFR gap means no rule applies)
- **Rule 141**: projects ≥₹100 crore require a Review Committee (Admin
  Ministry + IFA + Executing Agency) with power to accept up to 10%
  variation; discretionary below ₹100 crore

## Contract Management (Chapter 8, Rules 224–227A, p.58–62)

- **Rule 224**: contracts executed under Article 299(1) of the
  Constitution, "for and on behalf of the President"
- **Rule 225 — general contract principles** (p.58–61):
  - (iv) purchase orders suffice up to ₹2.5 lakh; a contract document is
    mandatory for works/purchases ≥₹10 lakh (a Letter of Acceptance
    suffices for ₹1–10 lakh where General/Special Conditions of Contract
    pre-exist)
  - (vi) contract document to be executed within 21 days of the Letter of
    Acceptance
  - (vii)–(viii) cost-plus contracts to be avoided; a Price Variation
    Clause applies only where delivery period exceeds 18 months
    (shorter-term contracts are firm/fixed price); detailed PVC mechanics
    (base date, formula, ceiling, cut-off dates) at (viii)(a)–(k)
  - (xiii) contracts ≥₹25 lakh copied to the Audit/Accounts Officer
  - (xv) no extension of delivery date except for force majeure events as
    provided in the contract
  - (xvi) a Liquidated Damages clause is mandatory (exemption only in
    exceptional, written-justified circumstances)
  - (xvii) a warranty clause is mandatory
  - (xix) no claim entertained after 3 years from arising
- **Rule 227** — Legal Advice: disputes go to conciliation/arbitration as
  provided in the contract, or to suit if no arbitration clause; legal/
  financial vetting is required
- **Rule 227A — Arbitration Awards** (p.61–62, inserted 29.10.2021):
  where a Ministry challenges an arbitral award, 75% of the award
  (including interest to date) must be paid against a Bank Guarantee into
  an Escrow Account (used first for lenders' dues, then project
  completion)

## GFR ↔ defence interaction points

- **Rule 146** is the explicit derogation letting DPM/DAP exist as
  separate defence instruments for military-operations procurement
- **Rules 88–89** carve "Defence Services" out of the standard
  Controller General of Accounts consolidation — MoD prepares its own
  Appropriation/Finance Accounts, evidencing a distinct accounting
  architecture even though GFR remains the umbrella instrument
- **DRDO** gets explicitly enhanced thresholds in three places: purchase
  without quotation (₹1,00,000 vs ₹50,000), Local Purchase Committee band
  (₹1,00,000–₹10,00,000 vs ₹50,000–₹5,00,000), and nomination-basis
  repair works (up to ₹5 crore) — the clearest explicit MoD-family
  carve-out in the GFR procurement chapter
- **Rule 144(x)** lets the Department of Expenditure restrict procurement
  from certain countries' bidders on "defence of India"/national-security
  grounds — a general-GFR provision that DPM/DAP's own vendor-eligibility
  restrictions (see the `dpm-revenue-procurement` skill's border-country
  vendor rules) implement in more detail
- No explicit GFR text says "Defence Ministry procurement is governed by
  its own manuals" — the linkage is implicit via Rule 146 and Rule 142's
  framing that departments may issue their own detailed instructions
  "broadly in conformity with the general rules"
