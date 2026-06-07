# S Corp Savings Estimator

A single-page, client-ready web app that shows the potential **payroll-tax savings**
of electing **S Corporation** status for a sole-member (single-member) LLC.

Enter a business's net profit, set a reasonable W-2 salary, and the tool compares:

- **Sole-member LLC** — all profit hit with 15.3% self-employment (SE) tax
- **S Corporation** — only the *salary* is subject to FICA; *distributions* are exempt

…then subtracts realistic S Corp compliance costs (payroll service, 1120-S prep,
state fees) to show an honest **net annual savings** figure.

## How to use it

Just open `index.html` in any web browser — no install, no build, no internet
required. Everything (math + styling) lives in that one file, so it's easy to
email to a client or present on a screen. Use the **Print / Save PDF** button to
hand off a clean one-pager.

## The assumptions (all editable in the app)

| Assumption | Default | Notes |
|---|---|---|
| Tax year / SS wage base | 2025 · $176,100 | Drives the Social Security cap |
| Reasonable salary | 40% of profit | Adjustable slider, 20%–80% |
| Payroll service | $800 / yr | |
| Extra tax prep (1120-S) | $1,200 / yr | |
| State fees / franchise tax | $0 | e.g. set to $800 for CA |

## What it intentionally leaves out

To keep the headline number trustworthy and easy to explain, the tool focuses on
SE/FICA tax — the well-understood S Corp benefit. It does **not** model federal/state
income tax (roughly a wash between the two structures, aside from the QBI and
½-SE-tax deductions), the 0.9% additional Medicare surtax, or state-specific rules.

**Not tax or legal advice.** Estimates only — confirm with a qualified CPA before electing.
