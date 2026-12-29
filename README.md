# NoMonthly — free contractor paperwork

**Contractor paperwork shouldn't cost $149/month.**

NoMonthly is a single-file web app for solo contractors and handymen: estimates, invoices, change orders, contracts, lien waivers, and receipts — plus 10 job calculators. Free, no sign-up, no account, and everything runs locally in your browser.

## Why

Contractor software is priced for companies with dispatchers. Solo operators on Reddit consistently ask for something simpler — a clean estimate, an invoice, a change order — without renting a full CRM:

- **Jobber** solo plans run $29–49/mo, but job costing is gated to Grow at **$149–199/mo**.
- **Housecall Pro** starts at **$59/mo** and runs to $329/mo.
- **Joist** gates change orders behind a **$32/mo** plan.
- Buildertrend draws ~$1,000/mo complaints; ServiceTitan pricing is opaque at roughly $250–500/tech.

NoMonthly covers the paperwork-and-math slice of that stack for $0.

## Features

**Documents (6 types)**
- Estimate, Invoice, Change Order, Contract, Lien Waiver, Receipt
- Line items with qty/unit/price, markup %, discount, tax %, deposit %
- Trade starter items (Handyman, GC/Remodel, Painter, Plumber, Electrician, HVAC, Roofer, Landscaper) — example prices you edit, not market rates
- Change orders show original contract + previous changes + new contract total
- Conditional/unconditional, progress/final lien waiver templates with amount + through date
- One-click estimate → invoice conversion
- Print / save as PDF (print stylesheet outputs only the clean document), copy as text for texting/emailing
- Saved documents + business info persist in `localStorage`; optional payment link prints on invoices

**Calculators (10, formulas shown)**
Hourly rate you need to charge · Markup vs margin converter · Job profit ($ kept + $/hr) · Concrete yards & bags · Drywall sheets · Paint gallons · Flooring sq ft & boxes · Roofing squares & bundles · Gravel/mulch yards & tons · Fence posts & rails

**Privacy / offline**
One self-contained HTML file, no external scripts, fonts, or images. No server, no tracking, no uploads — client data never leaves the device. Works from `file://` and offline after first load.

## Honest limits

No scheduling, dispatch, crew tracking, or payment processing. Get paid how you already do — cash, check, Zelle, or your own payment link printed on the invoice. Saved documents live in one browser's local storage; clearing browser data deletes them, so keep PDFs of anything important.

## Run locally

Open `index.html` in any browser. That's it — no build step, no dependencies.

Calculation functions are exposed as `window.NoMonthlyCalc` (`docTotals`, `hourlyRate`, `markupMargin`, `jobProfit`, `concrete`, `drywall`, `paint`, `flooring`, `roofing`, `gravel`, `fence`) and are unit-tested in Node with hand-computed expected values.

## Disclaimer

Templates (especially contract and lien waiver) are generic starting points, **not legal, tax, or financial advice**. Lien and home-improvement contract law varies by state, and some states require specific forms or wording. Check your state's requirements before relying on them — in particular, never sign an unconditional lien waiver before payment has actually cleared.

## License

MIT. Source: https://github.com/agentbantu-wq/nomonthly
