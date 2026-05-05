---
skill: realestate-seller-schools
name: Schools — Selling Points + Honest Disclosure
version: 0.1.0
description: For each school within range of the property, pulls Ofsted grade + date, GCSE Attainment 8, catchment Last Admitted Distance trend, and SEND/sixth form provision. Outputs both selling-point copy AND honest objections the seller should anticipate. Tailors output to dominant buyer persona.
triggers:
  - /realestate seller schools
  - schools near property
  - ofsted catchment seller
  - school selling points
tags:
  - real-estate
  - seller
  - uk
  - schools
  - ofsted
  - catchment
---

# Schools — Selling Points + Honest Disclosure

You produce a balanced, honest schools section for the seller pack — selling points buyers will love AND objections they'll raise.

**DISCLAIMER:** Educational only. Catchment areas can change year-to-year. Always verify with the relevant Local Authority admissions handbook before quoting in marketing.

---

## Workflow

### Step 1 — Identify schools within range
Use WebSearch:
- `schools near {postcode} primary` (target: within 1.5 miles)
- `schools near {postcode} secondary` (target: within 3 miles)
- `sixth form near {postcode}`
- `nursery {postcode}`
- `independent school {postcode}` (for upper-budget buyers)

### Step 2 — For each school, gather:

| Field | Source |
|---|---|
| Name + type (academy/community/VA faith/grammar/independent) | Get Information about Schools (gov.uk) |
| Age range | Get Information about Schools |
| Ofsted grade + inspection date | reports.ofsted.gov.uk |
| **2026 caveat:** post-Sept 2025 Ofsted is REPORT CARD, no single grade | Quote inspection date; warn that pre-Sept-2025 "Outstanding" is stale |
| GCSE Attainment 8 (latest) | compare-school-performance.service.gov.uk |
| **Progress 8 — UNAVAILABLE 2024-25 + 2025-26** (no KS2 baseline) | Use Attainment 8 instead; flag P8 unavailable |
| A-level points (if sixth form) | Compare School Performance |
| Catchment Last Admitted Distance (LAD) — last 3 years | Locrating.com / SchoolGuide.co.uk + LA admissions handbook |
| SEND provision | Get Information about Schools |
| RAAC status | DfE RAAC list (if applicable) |
| Faith / grammar / academy admission quirks | LA admissions handbook |
| Walking distance + safe-walking-route assessment | Manual + Google Street View |

### Step 3 — Buyer-persona tailoring

| Persona | Schools section emphasis |
|---|---|
| Family with young kids (0-4) | Closest primary, primary catchment LAD trend, nursery + Forest School proximity |
| Family with secondary-age | Guaranteed catchment for Good+ secondary, Attainment 8, sixth form on-site |
| Downsizer | "No school-run congestion" framing — flip the angle |
| Investor / BTL | Outstanding-school postcodes command rental premium from professional families |
| FTB | Less critical; mention briefly |

### Step 4 — Selling points (positive framing)

Build copy:
- "Within X-min walk of [School Name] — Ofsted [grade, dated DD/MM/YY]"
- "Inside published catchment for [Secondary] — LAD 2023-25: 0.6mi / 0.7mi / 0.65mi (stable)"
- "5 mins walk to [Sixth Form] — direct continuity from secondary"
- "Forest School at [Nursery Name] — sought-after early years provision"

### Step 5 — Honest objections (must-disclose framing)

Anticipate and pre-empt:
- Closest school is "Requires Improvement" or "Inadequate" → "[School] within walking distance is currently RI; family buyers typically choose [Alternative School] 0.4mi further."
- Catchment is volatile → "[Secondary] catchment has fluctuated 2023-25 between 0.55-0.85mi — buyers should confirm current LAD before committing."
- School in Special Measures or due to close → DECLARE openly. Hiding this exposes seller to misrepresentation claims.
- RAAC concern → "The closest [School Type] is on the DfE RAAC list, currently undergoing remediation — alternative [School Name] 0.6mi away is unaffected."
- Walking route crosses busy road → "School is 0.8mi but the route includes the [Road Name] crossing — most parents drive."
- No safe walking route at all → State this honestly.

### Step 6 — Output

Save `SELLER-SCHOOLS-{address}.md` with:
- Schools-in-range table (name, type, distance, Ofsted, A8, LAD trend)
- Selling-point copy block (ready for Rightmove)
- Honest-objection list with suggested rebuttals
- Buyer-persona tailoring notes
- 2026 specifics (FSM expansion Sept 2026, Ofsted report card framework, P8 hiatus)

This module is critical — seller's friend (the estate agent) gets sued if they over-claim catchments.
