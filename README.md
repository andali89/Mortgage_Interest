# 房贷计算器 Pro / Mortgage Interest Calculator

A compact Vue 3 + Ant Design Vue single-file app to simulate mortgage repayments for combined 公积金 (GJJ) and 商业贷款 (SY). Includes early lump-sum repayment strategies, plan saving/comparison, and Excel export of monthly schedules.

---

## Features / 功能

- Support for 公积金 + 商贷 combined loans
- Repayment methods: 等额本息 (equal payment) and 等额本金 (equal principal)
- Large lump-sum early repayment: fixed amount or use full GJJ balance
- Post-repay options: 缩短周期 (reduce term) or 减少月供 (reduce monthly payment)
- Save and compare multiple plans, view detailed monthly schedule and export to Excel
- End-to-end tests with Playwright

---

## Quick Start

Requirements:
- Node.js (recommended >= 16)

Local serve:

```bash
npm install
npm run serve
# open http://localhost:3000 (or open `index.html` directly in browser)
```

Run end-to-end tests (Playwright):

```bash
npm run test:e2e
```

---

## Where to look

- App entry: `index.html` (contains UI and core calculation logic)
- E2E tests: `tests/mortgage.spec.js`
- Project report: `PROJECT_REPORT.md` (design notes, recent fixes, suggestions)

---

## Development notes

- Core simulator: `simulate(calcForm)` in `index.html`. Consider extracting into module and adding unit tests for math correctness.
- Export function: `exportSchedule(plan?)` accepts an optional plan to export (helpful when exporting from compare view).
- Charts: kept for single-plan result view; compare charts were removed due to visual mismatch and may be reintroduced later with normalization.

---

## Contributing

1. Fork the repo
2. Create a branch for your feature/bugfix
3. Add tests when possible (Playwright tests live under `tests/`)
4. Open a PR with description of changes

---

## License

MIT (or change as needed)

---

If you want, I can also:
- Add unit tests for `simulate` and `getPmt` (Jest) — recommended
- Add a GitHub Actions workflow to run Playwright on push/PR

Prepared by: GitHub Copilot (Raptor mini (Preview))
Date: 2026-01-28
