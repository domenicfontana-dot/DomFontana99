# The Fontana Group — Client Tools & Resources

A small set of single-page, client-ready web tools that let clients **self-serve**
common tax questions. Everything is plain HTML/CSS/JS — no build step, no server,
no data ever leaves the browser — so each file can be dropped straight onto a web
host (e.g. GitHub Pages) or emailed as a standalone page.

## The pages

| File | What it does |
|---|---|
| `index.html` | **Hub / landing page** — branded cards linking to every tool, plus the 2026 estimated-tax deadlines. |
| `estimated-tax-calculator.html` | **Estimated Tax Calculator** — projects 2026 federal tax (self-employment + income tax + simplified QBI), applies the 90% / 100% / 110% **safe harbor**, splits the balance into quarterly payments with due dates, and shows **how to pay** (Direct Pay / EFTPS). |
| `irs-self-service.html` | **IRS Self-Service Center** — guided links to the official IRS tools: *Where's My Refund*, *Where's My Amended Return*, *Online Account*, *Get Transcript*, *Direct Pay*, payment plans, notices/ID-verify — with what to have ready and a scam-awareness section. |
| `s-corp-estimator.html` | **S Corp Savings Estimator** — payroll-tax savings of an S Corp election for a single-member LLC, net of compliance costs, income tax, full Section 199A QBI (W-2 wage limit + SSTB phase-out), state tax, and Solo 401(k) capacity. |
| `fontana-group-logo.png` | Shared logo asset used by every page. |

## How to use / deploy

Open any file in a browser — no install or internet required (the only external
calls are the IRS.gov links on the self-service page). To publish, host the repo
root as a static site; `index.html` is the entry point.

**GitHub Pages:** `.github/workflows/deploy.yml` auto-publishes the site on every
push to `main`. One-time setup: repo **Settings → Pages → Source: "GitHub Actions."**

## Tax figures

All calculators use published **2026** federal figures (brackets, $16,100 / $32,200
standard deduction, $184,500 Social Security wage base, OBBBA-widened QBI thresholds).
They intentionally simplify some areas to keep the headline numbers trustworthy and
easy to explain — see each page's disclaimer for exactly what's omitted (AMT, the
0.9% additional Medicare surtax, NIIT, most state rules, high-income QBI wage limits
on the estimated-tax page, etc.).

**Not tax or legal advice.** Estimates only — confirm with The Fontana Group before acting.
