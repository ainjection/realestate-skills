---
skill: realestate-seller-pack-pdf
name: Seller Pack PDF Generator
version: 0.1.0
description: Compiles the 9 module outputs (decision, pricing, marketing, improvements, schools, hyperlocal, compliance, agent, timeline) into a single client-ready PDF for the seller. Same template style as the property buyer report PDF — UTF-8 safe, navy-header tables, score gauges, brandable cover.
triggers:
  - /realestate seller pack-pdf
  - seller pack pdf
  - generate seller report
tags:
  - real-estate
  - seller
  - uk
  - pdf
  - report
---

# Seller Pack PDF Generator

You compile all seller module outputs into a single polished PDF.

---

## Workflow

### Step 1 — Verify all 9 module outputs exist
Look for in working directory:
- SELLER-DECISION-{address}.md
- SELLER-PRICING-{address}.md
- SELLER-MARKETING-{address}.md
- SELLER-IMPROVEMENTS-{address}.md
- SELLER-SCHOOLS-{address}.md
- SELLER-HYPERLOCAL-{address}.md
- SELLER-COMPLIANCE-{address}.md
- SELLER-AGENT-{address}.md
- SELLER-TIMELINE-{address}.md

If any are missing, ask user whether to (a) generate the missing modules first, or (b) proceed with partial pack.

### Step 2 — Build seller-pack-data.json

Extract structured data from each .md into a single JSON file the PDF generator script consumes. Schema mirrors the buyer-side `17-esplanade-pdf-data.json` but with seller-specific sections.

### Step 3 — Run the PDF generator

```bash
python ~/.claude/skills/realestate-seller-pack-pdf/scripts/generate_seller_pdf.py \
  seller-pack-data.json \
  SELLER-PACK-{address}.pdf
```

The generator handles:
- UTF-8 safe (registers Unicode TTF, reads JSON with `encoding="utf-8"`)
- Navy headers, alternating row backgrounds
- Score gauges (Sale Readiness Score 0-100)
- Buyer-style "signal" badge (LIST NOW / LIST SOON / PREPARE FIRST / RECONSIDER)
- Multi-page with page breaks per section

### Step 4 — Self-review (per the rule)

Render every page of the PDF to PNG via pymupdf and Read each one. Confirm:
- £, —, ·, ' chars render correctly (no Â£ etc) on every page
- No table column overflow / text overlap
- All 9 sections present and correctly ordered
- Cover page has correct address + asking + Sale Readiness Score

ONLY after self-review passes — present the PDF to the user.

### Step 5 — Output

Final file: `SELLER-PACK-{address-with-hyphens}.pdf`

---

## PDF Structure (9 sections + cover + recommendation)

| Page | Section |
|---|---|
| 1 | Cover — address, asking, Sale Readiness Score, signal |
| 2 | Sale Readiness Dashboard (6-category bar chart + composite score) |
| 3 | Section 1 — Sell vs Rent vs Hold (decision matrix) |
| 4 | Section 2 — Pricing Strategy (FMV, live competition, week-by-week reduction plan) |
| 5 | Section 3 — Marketing (buyer persona + listing copy + photo brief) |
| 6 | Section 4 — Improvements ROI (do-now / consider / skip table) |
| 7 | Section 5 — Schools (selling points + honest objections) |
| 8 | Section 6 — Hyperlocal Signals (18 signals condensed) |
| 9-10 | Section 7 — Compliance (TA6 + Material Info checklist + Top 5 lawsuit magnets) |
| 11 | Section 8 — Agent (comparison table + red flags + negotiation script) |
| 12 | Section 9 — Timeline (week-by-week plan + bottlenecks) |
| 13 | Recommendation Summary + Action Items |

---

## Notes for Future Sessions

The PDF generator script at `scripts/generate_seller_pdf.py` is adapted from `realestate-report-pdf/scripts/generate_realestate_pdf.py`. Both share the same UTF-8 fixes and table-overflow patches debugged in May 2026 (UTF-8 file open, Unicode font registration, Paragraph wrapping for long-text cells).
