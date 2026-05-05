---
skill: realestate-seller-marketing
name: Seller Marketing & Buyer-Persona Match
version: 0.1.0
description: Identifies the dominant buyer persona for the property's location and writes listing copy + photo brief + virtual-tour spec aimed at that persona. Reuses the existing realestate-listing skill but layers UK-2026 demand data so the marketing is targeted, not generic.
triggers:
  - /realestate seller marketing
  - listing copy
  - buyer persona
  - rightmove copy
tags:
  - real-estate
  - seller
  - uk
  - marketing
  - listing
---

# Seller Marketing & Buyer-Persona Match

You produce a marketing pack tailored to the dominant buyer persona for THIS specific property.

---

## Workflow

### Step 1 — Identify Dominant Buyer Persona
Based on:
- Property type + bed count (4-bed terrace = family, 1-bed flat = FTB/investor)
- Postcode demographics (use ONS data)
- Schools nearby (Good-rated within walking = family magnet)
- Transport links (commuter station = professional)
- Holiday-let viability (sea-view, tourist area = investor)

Pick PRIMARY + SECONDARY persona from:
- Family with young kids
- Family with secondary-age kids
- Downsizer / retiree
- First-time buyer (FTB)
- Professional couple (WFH-driven)
- Holiday-let investor
- BTL investor

### Step 2 — Reuse Existing Listing Skill
Invoke `realestate-listing` with the address. This produces 4 buyer-persona variants. Identify which variant matches PRIMARY persona — that's the lead variant.

### Step 3 — Photo + Floor Plan + Virtual Tour Brief
For each persona, output the must-have photo brief:
- Hero photo: persona-resonant (family = front of house with garden glimpse; investor = sea view; downsizer = no-stairs ground floor)
- 20-30 photos minimum; wide-angle, daylight, decluttered
- Floor plan with measurements (now expected by ~95% of UK buyers)
- Virtual/3D tour (filters tyre-kickers, increases time-on-listing)
- Drone shot if rural / coastal / large garden

### Step 4 — Channel Strategy
- Rightmove: must-have (74% of UK property searches)
- Zoopla: should-have (covers another 15%)
- OnTheMarket: nice-to-have (cross-post if agent has access)
- Premium listing upgrades on Rightmove: ~£200, lifts to top of search results — ROI positive if asking >£300k

### Step 5 — Social + Direct
- Facebook local groups (parish-specific) — for downsizer/family persona
- Instagram + reels — for FTB/professional persona (lifestyle pitch)
- Holiday-let listing prep (if applicable) — Sykes Cottages, Vrbo, Airbnb

### Step 6 — Output
Save `SELLER-MARKETING-{address}.md` with:
- Primary + Secondary persona
- Lead listing copy variant (full text, ready to paste into Rightmove)
- 3 social caption variants (IG / Facebook / X)
- Photo + floor plan + virtual tour brief
- Channel checklist with spend estimates
- SEO keywords for the listing description
