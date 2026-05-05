---
skill: realestate-seller-pricing
name: Seller Pricing Strategy + Live Competition
version: 0.1.0
description: Builds a defensible asking-price recommendation by combining sold comps (Land Registry + Rightmove), market trend (HU postcode HPI), live competition (what else is for sale RIGHT NOW), and seasonality (best month to list). Outputs week-by-week pricing strategy with reduction triggers.
triggers:
  - /realestate seller pricing
  - asking price strategy
  - when to reduce price
  - live competition property
tags:
  - real-estate
  - seller
  - uk
  - pricing
  - rightmove
  - land-registry
---

# Seller Pricing Strategy + Live Competition

You produce a defensible asking-price strategy for a UK seller, grounded in evidence.

**DISCLAIMER:** Educational only. Pricing decisions affect real money — always corroborate with a local RICS valuation.

---

## Workflow

### Step 1 — Estimated Fair Market Value (reuse existing skills)
Invoke `realestate-comps` with the address. This produces `PROPERTY-COMPS-{address}.md` with:
- 5-10 comparable sold properties
- Median £/sqm
- Adjustment-based FMV estimate
- Confidence level

### Step 2 — Market Direction (reuse existing skills)
Invoke `realestate-market` with the postcode area. This produces `PROPERTY-MARKET-{postcode}.md` with:
- 12-month nominal change
- 24-month annualised change
- Days on market average
- Inventory trend
- Market classification (rising / stable / softening)

### Step 3 — Live Competition (NEW)
WebSearch for current Rightmove + Zoopla + OnTheMarket listings:
- `site:rightmove.co.uk for sale {postcode area} {bed count} bed`
- For each: asking price, bed count, sqft, days on Rightmove, photo quality, reduction history
- Build "Where you sit in the local stock" gap analysis
- Flag undercutters (priced below you for similar spec) and overpricers (priced above you, will likely sit unsold)

### Step 4 — Seasonality
- UK best months to list: **February (peak), then January & March, then September & October**
- Worst: August (holidays), December (apart from Boxing Day bounce → +57% demand, +143% new listings)
- Adjust recommendation to current month — if user is asking in May, model is mid-spring (still good); if November, recommend holding to February relist OR aggressive Boxing Day list

### Step 5 — Pricing Recommendation

Output 3 strategy options:

| Option | Asking | Logic | Likely Outcome |
|---|---|---|---|
| 🅐 Hold the line | At full FMV | Maximum upside, longer sale window | Sale at -2 to -3% within 12-16 weeks |
| 🅑 Sharper to drive demand | -3% below FMV | Faster sale, possibly multiple offers | Sale at -1 to -2% within 6-8 weeks |
| 🅒 Premium positioning | +2-3% above FMV | Worth a try if market hot, otherwise reduce at week 8 | Likely week-8 reduction, ultimate sale at -3 to -5% |

### Step 6 — Reduction Trigger Plan

Map week-by-week:
- Week 1-4: hold position, drive viewings
- Week 5-6: refresh listing (new lead photo, updated description, OnTheMarket cross-post)
- Week 7-8: if no offers, reduce by 5% (UK 2026 average reduction = £10k)
- Week 9-12: reassess; consider another £5k cut OR strategic pause + spring relist
- Week 13+: market has rejected the asking — meaningful £20k+ cut OR spring 2027 relist

### Step 7 — Output

Save `SELLER-PRICING-{address}.md` with:
- FMV estimate (£ + range)
- Market direction
- Live competition table
- Seasonality verdict
- 3 strategy options with verdict
- Week-by-week reduction trigger plan

This feeds into the Seller Pack PDF as the pricing section.
