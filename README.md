# Darlehensrechner

A web-based German annuity loan calculator (**Darlehensrechner**) built with Svelte 5 and Vite. It simulates how annual special repayments (**Sondertilgungen**) impact either your monthly installment or total repayment duration.

## Features

- **Two calculation modes**
  - **Dynamische Rate (Target duration):** Enter a target term (1–60 years). After each special payment, the monthly annuity payment is recalculated over the remaining months.
  - **Konstante Rate (Fixed monthly rate):** Keep the regular monthly installment constant while special payments accelerate principal reduction and shorten the loan term.
- **Annual special payments (Sondertilgung):** Configure a percentage of the initial loan amount and choose the calendar month for the payment (applied starting from month 13; set to `0 %` to calculate without special payments).
- **Live results summary:** Instantly displays the initial (and final) monthly rate, total repayment duration, total interest paid, and total special payments.
- **Collapsible amortization schedule (Tilgungsplan):** Grouped by year with yearly totals, an expand/collapse-all toggle, and a month-by-month breakdown (regular rate, interest, principal, special payment, total payment, and remaining balance).
- **Validation & plausibility checks:** Guards against invalid inputs, monthly payments too low to cover interest, and repayment schedules exceeding 100 years.
- **Responsive & accessible UI:** Supports light and dark themes via `prefers-color-scheme`, keyboard-focusable scrollable tables, and clean styling with `@digicreon/mucss`.

## Tech Stack

- [Svelte 5](https://svelte.dev/)
- [Vite](https://vite.dev/)
- [`@digicreon/mucss`](https://www.npmjs.com/package/@digicreon/mucss)
- [Cloudflare Wrangler](https://developers.cloudflare.com/workers/wrangler/) (static site deployment)

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) and `npm`

### Installation

```bash
git clone https://github.com/mldwr/darlehensrechner_V2.git
cd darlehensrechner_V2
npm install
```

### Development

Start the local development server with hot module replacement:

```bash
npm run dev
```

### Build & Preview

Build the production bundle into `dist/` and preview it locally:

```bash
npm run build
npm run preview
```

## Deployment

The project is configured for deployment via Wrangler (`wrangler.jsonc`, serving `./dist` with single-page application routing):

```bash
npm run deploy
```

See [DEPLOYMENT.md](./DEPLOYMENT.md) for full Cloudflare setup and login instructions.

## Project Structure

```text
src/
├── App.svelte
├── app.css
├── main.js
└── lib/
    ├── Darlehensrechner.svelte        # Main calculator state & validation
    ├── components/
    │   ├── AppHeader.svelte           # Title & header
    │   ├── ModeToggle.svelte          # Dynamic vs. constant rate toggle
    │   ├── InputPanel.svelte          # Loan, start date & special payment inputs
    │   ├── StatCards.svelte           # Calculated summary metrics
    │   └── AmortizationTable.svelte   # Collapsible yearly/monthly schedule
    └── utils/
        └── loanCalculations.js        # Annuity formula & schedule builder
```
