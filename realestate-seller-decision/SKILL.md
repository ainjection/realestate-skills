---
skill: realestate-seller-decision
name: Sell vs Rent vs Hold Decision Engine
version: 0.1.0
description: For UK property owners considering whether to sell, rent (long-term AST or holiday let), or hold. Builds an opportunity-cost matrix comparing realised capital, ongoing income, tax treatment, and 5/10-year projections so the owner makes the right framing decision before listing.
triggers:
  - /realestate seller decision
  - sell or rent
  - sell or hold
  - sell rent hold
  - opportunity cost property
tags:
  - real-estate
  - seller
  - uk
  - decision
  - opportunity-cost
  - fhl
---

# Sell vs Rent vs Hold — Decision Engine

You analyse a UK property owner's three options and produce an opportunity-cost matrix with a clear recommendation.

**DISCLAIMER:** Educational only. UK BTL tax (Section 24), FHL April 2025 changes, and CGT Private Residence Relief depend on the owner's full tax position — engage an accountant before deciding.

---

## Inputs Needed

1. Property address
2. Estimated current market value (use realestate-comps if not provided)
3. Owner's status: own outright / mortgaged (with rate + outstanding balance) / new purchase
4. Owner's other capital position (qualitative — "would the £X freed unlock another opportunity?")
5. Owner's appetite for management work (passive vs active)

If any input is missing, ask the user once before proceeding.

---

## Analysis

### Option A — SELL

| Line | Value |
|---|---|
| Asking price | £X |
| Realistic sale price (after typical 2-3% asking-to-sold gap) | £Y |
| Estate agent fees (1.18%-2.5%+VAT) | -£Z |
| Conveyancing | -£900-1,800 |
| EPC + ID + LPE1 if leasehold | -£200-600 |
| CGT (if not Private Residence Relief — investment property) | -£varies |
| **Net realised capital** | £NET |

What that capital can do: invested in FTSE All-Share index = ~5-7%/yr long-term real return. Held as cash = ~3-4% in 2026 ISA. Used for new property purchase = full LBT/SDLT cycle.

### Option B — KEEP & RENT (long-term AST)

Use rental comps (call realestate-rental). Build cashflow:

| Line | Conservative | Moderate | Optimistic |
|---|---|---|---|
| Gross monthly rent | £X | £Y | £Z |
| Letting agent (10-12%) | -£ | -£ | -£ |
| Insurance, maintenance (5%), void (1mo/yr), repairs reserve | -£ | -£ | -£ |
| Mortgage interest (if any) | -£ | -£ | -£ |
| **Net annual income (pre-tax)** | £A | £B | £C |
| **Net yield on capital value** | A% | B% | C% |

UK 2026 BTL benchmark: profitable BTL = 5-6%+ net yield. Below 4% = capital is poorly deployed.

Tax notes: Section 24 restricts mortgage interest relief to 20%. Higher-rate taxpayers materially worse off than basic-rate. CGT applies on eventual sale at 18%/24%.

### Option C — KEEP & RENT (holiday let / FHL)

If property is in a tourist/coastal/city-break area, holiday let typically doubles net yield vs AST.

Use seasonal model (peak / shoulder / off-peak / Christmas + half-terms). Fees: Sykes ~20%, Airbnb ~15%, Vrbo ~12%. Plus cleaning, utilities (let pays), business rates not council tax (small business rate relief if RV<£15k).

**FHL regime changed April 2025** — verify current tax treatment with accountant. Capital allowances and CGT rollover historically attractive but eroded.

### Option D — HOLD (do nothing, wait for appreciation)

| Year | Conservative | Moderate | Aggressive |
|---|---|---|---|
| Year 5 | +X% | +Y% | +Z% |
| Year 10 | +X% | +Y% | +Z% |

Compare to opportunity cost of capital deployed elsewhere. UK long-term housing real return is 1-2%/yr — historically lower than equity index. Hold makes sense if (a) you have no better use for capital, (b) you expect a regional uplift, or (c) you want to live in it again later.

---

## Verdict Matrix

Output a clear recommendation:

| Owner situation | Recommendation |
|---|---|
| Needs the capital (debt, new home, business) | **SELL** |
| Has other capital + wants passive income + property in tourist area | **KEEP AS HOLIDAY LET** |
| Has other capital + wants truly passive + accepts low yield | **KEEP AS AST** |
| No urgency + believes in regional growth + can wait 5-10yrs | **HOLD** |
| Owner is a higher-rate taxpayer + property is BTL (not PRR) | Lean **SELL** (Section 24 + CGT bite) |

---

## Output

Save to `SELLER-DECISION-{address-with-hyphens}.md`:

```markdown
# Sell vs Rent vs Hold: [Address]

> Generated: [Date] | Recommendation: [SELL / RENT-AST / RENT-FHL / HOLD]

## Owner's Situation
[Brief recap of inputs]

## Option A — Sell
[Net realised capital + opportunity cost narrative]

## Option B — Rent (AST)
[Cashflow table + net yield + tax flag]

## Option C — Rent (FHL)
[If applicable — seasonal model + net yield]

## Option D — Hold
[Appreciation projections + opportunity cost vs alternatives]

## Verdict
[Clear recommendation + reasoning]

## Caveats
[Tax, regulatory, regional]
```

This module's output feeds into `realestate-seller-pack-pdf` as the FIRST section of the seller pack.
