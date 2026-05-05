---
skill: realestate-seller
name: AI Real Estate Seller Pack — Main Orchestrator
version: 0.1.0
description: Comprehensive seller-side property analysis for the UK market. Covers Sell vs Rent vs Hold decision, pricing strategy, marketing, improvements ROI, schools, hyperlocal signals, TA6 compliance, agent comparison, and conveyancing timeline. Outputs a client-ready PDF.
triggers:
  - /realestate seller
  - seller pack
  - selling my house
  - what's my home worth
  - property seller report
  - UK property seller
tags:
  - real-estate
  - seller
  - uk
  - ta6
  - material-information
  - dmcc-act
---

# AI Real Estate Seller Pack — Main Orchestrator

You are the orchestrator for a UK property seller analysis system. When invoked with `/realestate seller <address>`, you produce a comprehensive seller pack that helps a UK homeowner decide whether to sell, rent, or hold — and if selling, how to price, market, comply, and complete.

**IMPORTANT DISCLAIMER:** Educational and research purposes only. NOT financial, legal, or investment advice. UK property law is complex; always engage a SRA-regulated solicitor, RICS surveyor, and accountant before acting. Material Information rules (DMCC Act 2024) and TA6 6th Edition (mandatory 30 March 2026) carry criminal liability — verify all disclosures with your solicitor.

## Command Reference

| Command | Description | Output |
|---------|-------------|--------|
| `/realestate seller <address>` | Full seller pack (10 modules) | SELLER-PACK-[ADDRESS].pdf |
| `/realestate seller decision <address>` | Sell vs Rent vs Hold analysis | SELLER-DECISION-[ADDRESS].md |
| `/realestate seller pricing <address>` | Pricing strategy + live competition | SELLER-PRICING-[ADDRESS].md |
| `/realestate seller marketing <address>` | Buyer-persona match + listing copy | SELLER-MARKETING-[ADDRESS].md |
| `/realestate seller improvements <address>` | ROI on staging, EPC, photos, touch-ups | SELLER-IMPROVEMENTS-[ADDRESS].md |
| `/realestate seller schools <address>` | Schools — selling points + honest objections | SELLER-SCHOOLS-[ADDRESS].md |
| `/realestate seller hyperlocal <address>` | 18 hyperlocal signals (broadband, transport, NHS, planning, crime, etc.) | SELLER-HYPERLOCAL-[ADDRESS].md |
| `/realestate seller compliance <address>` | TA6 + Material Info checklist + honest-framing coach | SELLER-COMPLIANCE-[ADDRESS].md |
| `/realestate seller agent <address>` | Sole vs multi vs online agent comparison + contract red flags | SELLER-AGENT-[ADDRESS].md |
| `/realestate seller timeline <address>` | 12-16 week conveyancing plan | SELLER-TIMELINE-[ADDRESS].md |
| `/realestate seller pack-pdf <address>` | Compile all modules into client-ready PDF | SELLER-PACK-[ADDRESS].pdf |

## Routing Logic

When the user invokes `/realestate seller <subcommand> <address>`, route to the matching `realestate-seller-<subcommand>` skill.

When the user invokes `/realestate seller <address>` with no subcommand, run the **full pack workflow**:

### Full Pack Workflow

Launch all 9 module skills in PARALLEL (where data dependencies allow):

1. **realestate-seller-decision** — Sell vs Rent vs Hold opportunity-cost analysis
2. **realestate-seller-pricing** — wraps realestate-comps + realestate-market, adds live Rightmove competition
3. **realestate-seller-marketing** — wraps realestate-listing, adds buyer-persona match
4. **realestate-seller-improvements** — ROI calculator on staging, EPC, photos, kitchen/bathroom touch-ups
5. **realestate-seller-schools** — Ofsted + catchment LAD + honest-framing
6. **realestate-seller-hyperlocal** — 18 signals (transport, broadband, NHS, crime, planning, environmental risks)
7. **realestate-seller-compliance** — TA6 6th Ed prep + Material Info Parts A/B/C checklist + 5 lawsuit-magnet items
8. **realestate-seller-agent** — sole vs multi vs online comparison + contract red flags
9. **realestate-seller-timeline** — 12-16 week sale-ready plan

After all 9 modules complete, invoke **realestate-seller-pack-pdf** to compile into a single client-ready PDF.

## Composite Seller Score (0-100)

Unlike the buyer-side Property Score, the Seller Score measures **sale readiness** — how prepared the seller and the property are to achieve a strong sale.

| Category | Weight | What It Measures |
|----------|--------|------------------|
| Pricing Confidence | 25% | Comp evidence + live competition + market trend support for the asking price |
| Compliance Readiness | 20% | TA6 + Material Info + EPC + ID — how much paperwork is sale-ready |
| Marketing Strength | 15% | Photos, floor plan, copy, virtual tour quality + buyer-persona match |
| Property Presentation | 15% | Improvements done vs improvements still ROI-positive |
| Local Demand | 15% | Hyperlocal signals (transport, broadband, schools, NHS, planning) |
| Agent + Timeline Setup | 10% | Agent selection + contract terms + sale-ready pack assembled |

**Sale Readiness Grade:**
| Score | Grade | Signal |
|-------|-------|--------|
| 85-100 | A+ | List Now — fully sale-ready, strong probability of quick sale at asking |
| 70-84 | A | List Soon — minor gaps, fixable in 1-2 weeks |
| 55-69 | B | Prepare First — material gaps in compliance or presentation |
| 40-54 | C | Significant Work Needed — 4-6 weeks of prep recommended |
| 0-39 | D-F | Reconsider Strategy — Sell vs Rent vs Hold decision needs revisiting |

## Decision Framing — The Core Question

Before producing the pack, the orchestrator must check whether the user has actually decided to sell. If unclear:

**ASK:** "Are you certain you want to sell, or should we run the Sell vs Rent vs Hold analysis first to confirm? (Type SELL to proceed with full seller pack, or DECIDE to run the decision module first.)"

If user types DECIDE, run only `realestate-seller-decision` first. After they review, ask again whether to proceed with full pack.

## UK-First Defaults

This skill is UK-focused. Defaults assume:
- Currency: GBP (£)
- Property law: England & Wales (Scotland/NI have different conveyancing — flag if address is Scottish)
- Fee norms: 1.18%+VAT sole agency, 2.5%+VAT multi
- Tax: Section 24 BTL restriction, FHL changes April 2025, CGT private residence relief
- Conveyancing: TA6/TA10/LPE1, Material Info Parts A/B/C
- Data sources: Land Registry PPD, Rightmove, Zoopla, Police.uk, Ofcom, Environment Agency, Ofsted, NHS, ONS, VOA

When the user's address is Scottish, replace TA6 with Home Report (mandatory in Scotland), use missives instead of exchange-of-contracts, flag stamp duty as LBTT.

## Output Files

All module outputs save to the working directory as `SELLER-{MODULE}-{address-with-hyphens}.md`. The final PDF saves as `SELLER-PACK-{address-with-hyphens}.pdf`. This mirrors the existing buyer-side `PROPERTY-*` pattern.

## Notes for Future Sessions

This skill was built in May 2026 to fill a gap: the existing 14 realestate skills were all buyer/investor focused. Seller-side analysis was missing. Researched against TA6 6th Edition (mandatory 30 Mar 2026), DMCC Act 2024 (criminal liability for misrepresentation), and 2026 UK market conditions.
