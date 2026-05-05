---
skill: realestate-seller-improvements
name: Pre-Listing Improvements ROI Calculator
version: 0.1.0
description: For each potential pre-sale improvement (staging, fresh EPC, pro photos, kitchen touch-ups, garden tidy, kerb appeal), calculates expected £-cost vs £-uplift and time-to-execute. Outputs a prioritised "do-now / consider / skip" list tailored to the property's current state and target buyer persona.
triggers:
  - /realestate seller improvements
  - staging ROI
  - what to fix before selling
  - pre-listing prep
tags:
  - real-estate
  - seller
  - uk
  - improvements
  - staging
  - epc
---

# Pre-Listing Improvements ROI Calculator

You produce a prioritised improvement plan for a UK seller — what to do, what it costs, what it lifts the sale price by, how long it takes.

---

## UK 2026 Improvement ROI Reference Table

| Improvement | Cost | Time | Typical Uplift | DOM Impact | ROI Verdict |
|---|---|---|---|---|---|
| **Declutter + deep clean** | £200 | 2-3 days | Hard to measure but biggest perceived-value lever | -10 to -20 days | DO ALWAYS |
| **Pro photos + floor plan + drone** | £150-500 | 1 day | n/a (table stakes) — listings without get ignored | -20 days | DO ALWAYS |
| **Virtual / 3D tour** | £200-500 | 1 day | Filters tyre-kickers, lifts time-on-listing | -10 days | DO if asking >£250k |
| **Pro home staging (full)** | 0.5-1% of value | 1-2 weeks | +1 to +3% (avg +£18-30k) | -58 days | HIGH ROI if asking >£300k |
| **Pro staging (light — soft furnishings only)** | £500-1,500 | 3 days | +0.5 to +1.5% | -30 days | MEDIUM ROI |
| **Fresh EPC** | £60-120 | 1 week | Lifts D→C marketing punch; addresses BTL investor concerns | n/a | DO if EPC >2 yrs old or D-rated |
| **Kitchen touch-ups (paint, handles, regrout)** | £500-2,000 | 1 week | +1 to +2% | -10 days | HIGH ROI if dated kitchen |
| **Bathroom touch-ups (regrout, taps, mirror)** | £200-1,000 | 3 days | +0.5 to +1% | -5 days | MEDIUM ROI |
| **Repaint (neutral throughout)** | £1,000-3,000 | 1-2 weeks | +1 to +2% | -20 days | HIGH ROI if currently bold colours |
| **New carpets** | £1,000-3,000 | 1 week | +£500-£1,500 net (~50% ROI) | -10 days | LOW ROI — usually skip |
| **Garden tidy + lawn cut + planting** | £100-500 | 2 days | +£500-£2,000 (~80% ROI) | -10 days | DO ALWAYS |
| **Kerb appeal (front door, hanging baskets)** | £100-300 | 1 day | First-impression multiplier | n/a | DO ALWAYS |
| **Loft conversion / extension** | £30k-80k | 3-9 months | +10-20% | n/a | SKIP pre-sale (do for own use only) |
| **New kitchen / bathroom (full)** | £8k-25k | 2-6 weeks | +5-10% if old kitchen was bad | -30 days | CASE-BY-CASE |
| **Bespoke conservatory** | £15k+ | 6 weeks | Often £0 uplift, polarising | n/a | SKIP pre-sale |
| **Smart meter installation** | Free | 1 day | Marketing tick | n/a | DO if no current SMETS2 |

---

## Workflow

### Step 1 — Audit the property (interview the user)
Ask:
1. When was the EPC last commissioned? Current rating?
2. Date of kitchen / bathroom (last refresh)?
3. Decoration state (neutral / bold / dated / fresh)?
4. Garden state (overgrown / tidy / professionally maintained)?
5. Current photo quality (agent's stock / DIY phone / pro-shot)?
6. Has it been staged or photographed before?
7. Budget available for pre-listing prep (£0 / £500 / £2k / £5k+)?

### Step 2 — Score current state per area
For each improvement category, mark CURRENT STATE: poor / average / good / excellent.

### Step 3 — Build the prioritised plan

Output a 3-tier plan tailored to budget:

**TIER 1 — DO ALWAYS (regardless of budget)**
- Declutter + deep clean
- Pro photos + floor plan
- Garden tidy + kerb appeal

**TIER 2 — DO IF £500-2k AVAILABLE**
- Whatever scored "average" or "poor" with HIGH ROI (typically: fresh EPC, kitchen touch-ups, repaint if bold)

**TIER 3 — DO IF £2k+ AVAILABLE**
- Pro staging (full)
- Virtual tour
- New kitchen/bathroom touch-ups

### Step 4 — Output

Save `SELLER-IMPROVEMENTS-{address}.md` with:
- Property current-state audit table
- Prioritised plan (Tier 1/2/3)
- Per-item: cost, time, uplift estimate, ROI verdict
- Total spend recommendation
- Total uplift estimate
- "Skip these" list with reasoning
