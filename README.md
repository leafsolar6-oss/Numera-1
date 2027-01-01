# Numera — Loan, Mortgage & Compound Interest Calculators

A bright, mobile-friendly calculator site covering **36 countries**, each with
its own currency, number formatting, realistic defaults, slider ranges and
local terminology (PMI / CMHC / LMI, council tax, IPTU, strata fees, …).

- **Loan calculator** — fixed-rate loans from **1 month** to 40 years, cent-accurate
  amortization, extra-payment savings, payoff date.
- **Mortgage calculator** — home price + down payment, taxes/insurance/fees that
  escalate with inflation, mortgage insurance that stops at 20% equity, upfront
  premiums (Canada CMHC, Australia LMI) added to the loan, Canadian semi-annual
  compounding, cash-to-close.
- **Compound interest calculator** — contributions, compounding frequency,
  start/end-of-period timing, optional inflation ("today's money") view.

**Country-first flow:** pick your country (auto-detected from IP on first visit,
changeable anytime) — every default, range, label and number format follows.
Your numbers are remembered per country on your device.

**On phones:** sliders + big − / ＋ steppers (tap or hold). The on-screen
keyboard only appears when you tap a value to type an exact number.

**Exports:** CSV schedule, Excel `.xlsx` schedule, printable/PDF report, and a
shareable results image (WhatsApp-ready).

100% client-side and private — no accounts, no tracking, no server.

## Run locally

```bash
npm install
npm run dev      # development server
npm run build    # production build → dist/index.html (single self-contained file)
```

Stack: React 19 · Vite 7 · Tailwind CSS 4 · Recharts · Lucide icons.

## Deploy

`npm run build` produces a single `dist/index.html` with everything inlined —
host that one file anywhere static (Vercel, Netlify, any web server), or drop
it onto [vercel.com/new](https://vercel.com/new).
