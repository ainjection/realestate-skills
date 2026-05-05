# Real Estate Skills for Claude Code

A pack of 26 Claude Code skills for analysing residential property — buyer-side, investor-side, and **UK seller-side** (with TA6 6th Ed + Material Information / DMCC Act 2024 compliance baked in).

> ⚠️ **Educational / research use only. Not financial or legal advice. Always consult licensed professionals.**

---

## Install

### Windows
```powershell
cd $env:USERPROFILE\.claude\skills
git clone https://github.com/ainjection/realestate-skills.git temp
Move-Item temp\realestate* .
Remove-Item temp -Recurse
```

### macOS / Linux
```bash
cd ~/.claude/skills
git clone https://github.com/ainjection/realestate-skills.git temp
mv temp/realestate* .
rm -rf temp
```

Restart Claude Code, then run a skill (see below).

---

## Skills Included

### 🏠 Buyer / Investor (15)

| Skill | Command | Purpose |
|---|---|---|
| `realestate` | `/realestate <address>` | Main orchestrator |
| `realestate-analyze` | `/realestate analyze <address>` | Full deep-dive |
| `realestate-quick` | `/realestate quick <address>` | Fast snapshot |
| `realestate-comps` | `/realestate comps <address>` | Comparable sales |
| `realestate-market` | `/realestate market <area>` | Market trends |
| `realestate-neighborhood` | `/realestate neighborhood <address>` | Schools / crime / walkability |
| `realestate-rental` | `/realestate rental <address>` | Rent analysis |
| `realestate-mortgage` | `/realestate mortgage <details>` | Mortgage calculations |
| `realestate-flip` | `/realestate flip <address>` | Flip ROI |
| `realestate-invest` | `/realestate invest <address>` | Buy-to-let / BRRRR |
| `realestate-commercial` | `/realestate commercial <address>` | Commercial deals |
| `realestate-listing` | `/realestate listing <address>` | Generate sale listing |
| `realestate-screen` | `/realestate screen <address>` | Quick yes/no screen |
| `realestate-compare` | `/realestate compare <A> <B>` | Side-by-side comparison |
| `realestate-report-pdf` | `/realestate report-pdf <address>` | PDF report generator |

### 🇬🇧 UK Seller-Side (11)

| Skill | Command | Purpose |
|---|---|---|
| `realestate-seller` | `/realestate seller <UK address>` | Orchestrator — runs full pack |
| `realestate-seller-decision` | `/realestate seller decision <address>` | Sell vs Rent vs Hold |
| `realestate-seller-pricing` | `/realestate seller pricing <address>` | Price strategy |
| `realestate-seller-marketing` | `/realestate seller marketing <address>` | Listing / photo / video plan |
| `realestate-seller-improvements` | `/realestate seller improvements <address>` | ROI on repairs |
| `realestate-seller-schools` | `/realestate seller schools <address>` | Catchment data |
| `realestate-seller-hyperlocal` | `/realestate seller hyperlocal <address>` | 18 local signals |
| `realestate-seller-compliance` | `/realestate seller compliance <address>` | TA6 / Material Info / DMCC Act |
| `realestate-seller-agent` | `/realestate seller agent <address>` | Agent comparison |
| `realestate-seller-timeline` | `/realestate seller timeline <address>` | Conveyancing timeline |
| `realestate-seller-pack-pdf` | `/realestate seller pack-pdf <address>` | Bundle into one PDF |

---

## Example

```
/realestate seller 17 Esplanade Hornsea HU18 1NQ
```

Generates 9 markdown reports + a single client-ready PDF including:
- Sale Readiness Score (0–100)
- Pricing strategy with comparable evidence
- Marketing plan + buyer personas
- Improvements ROI
- TA6 / Material Information compliance checklist
- Agent comparison
- Conveyancing timeline

---

## Key UK Facts (correct as of May 2026)

- TA6 6th Edition mandatory from 30 March 2026
- Material Information Parts A/B/C are **criminal** under DMCC Act 2024 (since 6 April 2025)
- Top 5 lawsuit magnets: Japanese knotweed, flood, neighbour disputes, subsidence, unauthorised building work
- Estate agent fees: sole 1.18–1.42% inc VAT, multi 2.5–3%, online £500–1,500 fixed
- ⚠️ Avoid sole-selling-rights and ready-willing-able contract clauses
- Conveyancing typical 12–16 weeks (chain-free 8–10, leasehold 16–20)
- February best month to list (68.9% completion rate)
- Pro staging: +1–3% uplift, –58 days on market
- Correctly priced = 32 days to sell, overpriced = 99 days

---

## Requirements

- [Claude Code](https://docs.claude.com/en/docs/claude-code) installed
- For PDF generators: Python 3 + `reportlab` (`pip install reportlab`)

---

## License

MIT — use, modify, share. Attribution appreciated.
