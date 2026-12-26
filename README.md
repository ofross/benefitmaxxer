# BenefitMaxxer

**Track your credit card benefits automatically from your spending data.**

🔗 **Live site: [ofross.github.io/benefitmaxxer](https://ofross.github.io/benefitmaxxer)**

---

## What it does

BenefitMaxxer is a client-side web app that helps you get the most out of your credit cards. Upload a CSV export from your bank, select the cards you hold, and the app shows you which benefits you've used, what's left to redeem, and whether your cards are actually worth their annual fees.

- **94 credit cards** across Chase, Amex, Citi, BofA, Capital One, Wells Fargo, Discover, and more
- **Auto-detects bank CSV format** — supports Chase, Amex, Citi, BofA, Capital One, and Wells Fargo exports
- **Tracks all credit types** — annual, monthly, quarterly, and semi-annual statement credits
- **Overlap detection** — flags duplicate benefits across your cards and recommends which to keep or cancel
- **Local by default** — CSV uploads are parsed in your browser and never leave it; no account needed
- **Optional bank import** — connect via Plaid (through a small Cloudflare Worker that keeps no data) or Copilot Money instead of uploading CSVs

## How to use

1. **Select your cards** — search and filter by issuer, select everything you hold
2. **Upload spending CSVs** — export from each bank's website and drag them in (one per account)
3. **View your dashboard** — see used vs. remaining benefits, cashback estimates, and card recommendations

## Running locally

Just open `index.html` in any modern browser — no build step, no dependencies to install.

```bash
open index.html
```
