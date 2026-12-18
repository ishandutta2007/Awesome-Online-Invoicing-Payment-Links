# Awesome-Online-Invoicing-Payment-Links

![Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Online-Invoicing-Payment-Links?style=flat-square&color=yellow" alt="Stars" />
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Online-Invoicing-Payment-Links?style=flat-square&color=blue" alt="Forks" />
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Online-Invoicing-Payment-Links?style=flat-square&color=red" alt="Issues" />
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Online-Invoicing-Payment-Links?style=flat-square&color=green" alt="Last Commit" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
</p>

## 🎯 Sector Overview & Market Dynamics

The **global online invoicing & payment links market** is estimated at **$12–15B ARR** (2024), growing at ~12% CAGR. The sector is **moderately concentrated** at the top (Stripe, Intuit/QuickBooks, Block/Square, PayPal, Xero control ~60% of SMB mindshare) but has a **long tail of 50+ viable niche players**—vertical SaaS (HoneyBook for creatives), accounting-led (Zoho, Wave), and open-source self-hosted (Invoice Ninja, Crater)—creating healthy fragmentation for freelancers and SMBs to choose best-fit tools.

---

## 📊 SaaS/Hosted Platforms Comparison

| Product | Company Size (Revenue/Valuation) | Starting Price (Paid Tier) | Free Tier Limits | Key Features | Best For |
|---------|----------------------------------|----------------------------|------------------|--------------|----------|
| [Stripe Hosted Invoice Page](https://stripe.com/invoicing) | ~$65B valuation, $14B+ revenue | **0.4% per paid invoice** (Starter) / **0.5%** (Plus) + 2.9%+$0.30 processing | Pay-as-you-go, no monthly fee; **no forever-free invoicing tier** (per-invoice fee always applies) | Hosted page, customer portal, smart retries, auto-reconciliation, 135+ currencies | Teams wanting invoices + payments in one Stripe environment |
| [QuickBooks Online](https://quickbooks.intuit.com/) | Intuit: ~$14B+ revenue | **$19/mo** (Simple Start, 50% off $38) | **1 user, 2 invoices/month, 1 bank connection** (forever free tier) | Automated bookkeeping, bulk invoicing, Payments AI, accountant access | Businesses whose accountant works in QuickBooks |
| [Xero](https://www.xero.com/) | ~$1.3B+ ARR | **$3.50/mo** (Lite, first 36 mo) then $7 | **No forever-free plan**; 30-day free trial only (unlimited invoices during trial) | Unlimited users, cash flow forecast, project tracking, 1000+ integrations | Firms needing multi-user access without per-seat fees |
| [Square Invoices](https://squareup.com/) | Block: ~$20B+ revenue | **Free** (pay 2.2% per online card payment) | **Free forever: unlimited invoices, recurring payments, estimates** | Card on File, repeat payments, POS integration, instant deposits | SMBs wanting free invoicing with low card fees |
| [PayPal Invoicing](https://www.paypal.com/) | ~$30B+ revenue | **Free** (pay 2.9%+$0.30 per paid invoice) | **Free forever: no setup/monthly fees, unlimited invoices** | QR codes, Venmo/Pay Later/Apple Pay/ACH, recurring, batch CSV | Businesses wanting broad payment methods with no monthly fee |
| [Zoho Invoice](https://www.zoho.com/invoice/) | Zoho Corp: ~$1B+ revenue | **Free forever** (no paid tier) | **Forever free: unlimited invoices, clients, estimates, expenses, 30+ reports** | Recurring payments, localized gateways, time tracking, client portal | Freelancers/small businesses wanting feature-rich free invoicing |
| [Wave](https://www.waveapps.com/) | H&R Block owned | **$19/mo** (Pro) | **Free forever: unlimited invoices, estimates, bills, accounting** | Bank import, recurring invoices (Pro), receipt scanning, double-entry accounting | Sole traders wanting free accounting + optional recurring billing |
| [FreshBooks](https://www.freshbooks.com/) | ~$100–200M ARR, ~$1B+ valuation | **$9.50/mo** (Lite, 5 billable clients) | **No forever-free plan**; 30-day free trial only (all features) | Client portal, late fees/reminders, deposits, subscriptions, time tracking | Consultancies with short client lists wanting polished UX |
| [Invoice2go](https://invoice.2go.com/) | Bill.com owned, ~$50M+ revenue | **$10.99/mo** (Starter) | **No forever-free plan**; 30-day free trial only | 8 templates, logo designer, expense tracking, receipt photos, reports | Mobile-first freelancers/contractors wanting app-centric workflow |
| [HoneyBook](https://www.honeybook.com/) | ~$100M+ ARR, ~$1B+ valuation | **$29/mo** (Starter, annual) | **No forever-free plan**; 7-day free trial only | Clientflow: invoices, proposals, contracts, scheduling, AI call recording | Event/service pros wanting unified client management + invoicing |

> **Sorted by company size (revenue/valuation) descending** — larger platforms first for enterprise-readiness signal.

---

## 🔓 Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | License | Description | Payment Links / Gateways | Best For |
|---------|---------|---------|-------------|--------------------------|----------|
| [Invoice Ninja](https://github.com/invoiceninja/invoiceninja) | [![Stars](https://img.shields.io/github/stars/invoiceninja/invoiceninja?style=social)](https://github.com/invoiceninja/invoiceninja/stargazers) | Elastic v2 | Complete invoicing platform with native **Payment Links**—shareable URLs for one-time/recurring products, promo codes, client self-service portal | **10+ native gateways**: Stripe, PayPal, Square, Authorize.net, Braintree, GoCardless, Mollie, PayStack, Razorpay, Flutterwave | Self-hosters wanting the most complete OSS invoicing with native Payment Links & gateways |
| [Akaunting](https://github.com/akaunting/akaunting) | [![Stars](https://img.shields.io/github/stars/akaunting/akaunting?style=social)](https://github.com/akaunting/akaunting/stargazers) | GPL-3.0 | Full online accounting + invoicing — double-entry, multi-currency, client portal, REST API, app store for extensions | Stripe, PayPal, Mollie, Razorpay, PayStack via official/3rd-party apps | Businesses wanting accounting + invoicing in one self-hosted package |
| [Crater](https://github.com/crater-invoice-inc/crater) | [![Stars](https://img.shields.io/github/stars/crater-invoice-inc/crater?style=social)](https://github.com/crater-invoice-inc/crater/stargazers) | AGPL-3.0 | Laravel-based invoicing — estimates, expenses, recurring invoices, basic reporting, customer portal | **Manual payment tracking only** — no native gateways (community PRs exist for Stripe) | Freelancers handling payments offline (bank transfer/checks) wanting clean UI |
| [Dolibarr](https://github.com/Dolibarr/dolibarr) | [![Stars](https://img.shields.io/github/stars/Dolibarr/dolibarr?style=social)](https://github.com/Dolibarr/dolibarr/stargazers) | GPL-3.0 | ERP/CRM suite — invoices, orders, stock, accounting, HR, projects, POS, 100+ modules | Stripe, PayPal, Paybox, SystemPay, Mollie via modules | SMBs needing full ERP + invoicing in one self-hosted system |
| [Kill Bill](https://github.com/killbill/killbill) | [![Stars](https://img.shields.io/github/stars/killbill/killbill?style=social)](https://github.com/killbill/killbill/stargazers) | Apache-2.0 | Enterprise subscription billing & payments platform — invoices, subscriptions, dunning, catalog, multi-tenant | **20+ payment plugins**: Stripe, Braintree, Adyen, GoCardless, PayPal, Worldpay, custom | Dev teams building custom SaaS billing stacks needing battle-tested core |
| [Kimai](https://github.com/kimai/kimai) | [![Stars](https://img.shields.io/github/stars/kimai/kimai?style=social)](https://github.com/kimai/kimai/stargazers) | MIT | #1 open-source time-tracking — timesheets, reports, **invoices from timesheets**, rates, budgets, teams | Stripe, PayPal, Mollie via extensions; manual marking paid | Agencies/freelancers tracking time → generating invoices from hours |
| [InvoicePlane](https://github.com/InvoicePlane/InvoicePlane) | [![Stars](https://img.shields.io/github/stars/InvoicePlane/InvoicePlane?style=social)](https://github.com/InvoicePlane/InvoicePlane/stargazers) | MIT | Self-hosted invoicing — clients, invoices, payments, quotes, recurring, tax, reports, multi-lang | Stripe, PayPal, Mollie, PayStack via payment drivers | Simple self-hosted invoicing with basic online payment support |
| [SolidInvoice](https://github.com/solidinvoice/solidinvoice) | [![Stars](https://img.shields.io/github/stars/solidinvoice/solidinvoice?style=social)](https://github.com/solidinvoice/solidinvoice/stargazers) | MIT | Free invoicing — quotes→invoices, card/PayPal pay buttons, auto-mark paid on payment receipt | Stripe, PayPal (built-in), manual | Freelancers wanting lightweight free invoicing with embedded pay buttons |
| [InvoiceShelf](https://github.com/InvoiceShelf/InvoiceShelf) | [![Stars](https://img.shields.io/github/stars/InvoiceShelf/InvoiceShelf?style=social)](https://github.com/InvoiceShelf/InvoiceShelf/stargazers) | MIT | Laravel invoicing — clients, products, recurring, expenses, reports, multi-currency, PDF | Stripe, PayPal, Razorpay, Flutterwave, PayStack via gateways | Teams wanting modern Laravel invoicing with multiple gateway options |

> **Sorted by GitHub_Stars (descending)** — community adoption signal.

---

## 🛠 Additional Strong Open-Source Options

- **Snipe-IT** ([15.4k ⭐](https://github.com/grokability/snipe-it/stargazers)) — IT asset/license management with invoicing module for hardware procurement tracking
- **ERPNext** ([23k+ ⭐](https://github.com/frappe/erpnext/stargazers)) — Full ERP (accounting, inventory, HR, CRM) with invoicing & payment integration
- **Odoo Community** ([40k+ ⭐](https://github.com/odoo/odoo/stargazers)) — Modular ERP with invoicing, subscriptions, payment acquirers (Stripe, PayPal, etc.)
- **Flectra** ([2.5k ⭐](https://github.com/flectrahq/flectra/stargazers)) — Odoo fork, open-source ERP with invoicing & payment modules
- **Manager.io** (Desktop/Server) — Free accounting + invoicing, offline-first, no cloud dependency
- **HospitalRun** — Healthcare-focused with billing/invoicing module

---

## 📝 How to Contribute

1. **Fork** the repo
2. **Add/edit entries** in `README.md` (follow existing table format)
3. Include: **name, link, 1–2 sentence description, SaaS vs open-source, pricing, free tier limits, company size (for SaaS), GitHub_Stars (for OSS)**
4. Submit **PR** with a short explanation

⭐ **Star the repo** if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Payment links ≠ invoicing ≠ clientflow** are distinct:
  - **Stripe Hosted Invoice Page / PayPal Invoicing** → payment-focused invoicing tools (hosted payment pages)
  - **FreshBooks, Wave, Zoho Invoice** → invoicing platforms with broader accounting features
  - **HoneyBook** → clientflow platform (invoices + proposals + contracts + scheduling)
  - These solve different problems and are not interchangeable.
- **Stripe Invoicing charges two separate fees**: 0.4% (Starter) or 0.5% (Plus) **invoicing fee** on top of payment processing (2.9% + $0.30 domestic cards). Generating invoices in free Zoho Invoice and using Stripe only as payment gateway avoids the invoicing layer fee.
- **FreshBooks meters billable clients, not invoices**: Lite caps at 5 clients, Plus at 50, Premium unlimited — growing your client base forces a plan change regardless of work volume.
- **Invoice Ninja is source-available, not OSI open source**: Elastic License v2 — self-hosting permitted, but hosted connection requires Pro/Enterprise. Payment Links require gateway configuration — Invoice Ninja does not process payments itself.
- **Crater does not process payments**: Tracks manual payments only — no native Stripe/PayPal gateway integration. Choose Invoice Ninja if clients need to pay online.

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Online-Invoicing-Payment-Links&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Online-Invoicing-Payment-Links&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Online-Invoicing-Payment-Links&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Online-Invoicing-Payment-Links&type=date&legend=top-left)

---

## ❤️ Support

Thank you for using **Awesome-Online-Invoicing-Payment-Links**! 🙏

If this curated list helped you discover the right invoicing or payment link tool, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with fellow freelancers, founders, and developers
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) — every sponsorship fuels more curated awesome lists!

---

<p align="center">
  <strong>Made for freelancers, small business owners, and developers evaluating online invoicing and payment link infrastructure.</strong><br>
  Let's make invoicing choices more open, fee-transparent, and operationally honest. 🚀
</p>
