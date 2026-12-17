# Awesome-Online-Invoicing-Payment-Links

# Top Online Invoicing & Payment Links Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Hosted Checkout, Recurring Billing & Self-Hosted Payment Link Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Online Invoicing & Payment Links**. These tools let businesses create shareable payment pages, send invoices with embedded checkout, and collect recurring revenue—without building payment infrastructure from scratch.

**Examples** include Stripe Hosted Invoice Page, FreshBooks, Wave, Zoho Invoice, QuickBooks Online, Xero, PayPal Invoicing, Square Invoices, Invoice2go, HoneyBook, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence**, led by **Invoice Ninja**—a source-available (Elastic License v2) platform with native Payment Links, 10+ payment gateways, and a client portal . **Beast Invoices** provides WordPress-native invoicing with public payment pages and manual payment verification . **SolidInvoice** offers free invoicing with card and PayPal pay buttons . The gap versus SaaS is **managed payment processing and tax compliance**—Stripe and PayPal bundle processing and collections, while open-source tools require you to connect your own gateways.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Stripe Hosted Invoice Page](https://stripe.com/invoicing)**  
  Email customers a unique link to a Stripe-hosted invoice page—they view, pay, and self-manage from there . **Pricing**: **0.4% per paid invoice** (Starter) or **0.5%** (Plus, includes Quotes)—on top of Stripe Payments processing (2.9% + $0.30 domestic cards) . **Included features**: hosted page, insights/analytics, customer portal, automatic collection with smart retries, invoice auto-reconciliation for ACH/wire . **Best for**: teams wanting invoices and payments in one Stripe environment with minimal integration effort.

- **[FreshBooks](https://www.freshbooks.com/)**  
  **Checkout Links** get you paid without invoicing . **Pricing metered by billable clients**: Lite **5 clients**, Plus **50**, Premium unlimited; team members **£8/mo per person** . **Features**: client self-service portal, unlimited invoices, automated recurring invoices, scheduled late fees, automated late reminders, deposits, subscriptions, secure card storage . **Best for**: consultancies with a short client list wanting a polished invoicing and payment link experience.

- **[Wave](https://www.waveapps.com/)**  
  **Starter free** with unlimited invoices, estimates, and bills . **Pro $19/mo** adds recurring invoices and automatic bank transaction import . **Payment processing**: 2.9% + $0.60 per credit card transaction (first 10/month at 2.9% + $0) . **Best for**: sole traders wanting free invoicing with real accounting and optional recurring billing.

- **[Zoho Invoice](https://www.zoho.com/invoice/)**  
  **Forever free** with no paid tier—professional templates, recurring payments, localized gateways, estimates/quotes, expense tracking, project time tracking, 30+ reports . **In-app purchases** exist on the Mac app (Basic $10.99/mo, Standard $21.99/mo, Professional $32.99/mo) for additional features . **Best for**: freelancers and small businesses wanting feature-rich free invoicing with payment collection.

- **[QuickBooks Online](https://quickbooks.intuit.com/)**  
  **Free plan**: 1 user, 2 invoices/month, 1 bank connection . **Simple Start $38/mo (50% off $19)**: 1 user, invoice and get paid with QuickBooks Payments . **Plus $140/mo ($70)**: 5 users, automated bookkeeping, bulk invoicing beta, Payments AI . **Advanced $340/mo ($170)**: 25 users, batch invoices, workflow automation . **Best for**: businesses whose accountant works in QuickBooks and wants invoicing integrated with bookkeeping.

- **[Xero](https://www.xero.com/)**  
  **No per-user license fees**—unlimited users on every plan . **Lite $3.50/mo (first 36 months, then $7)**: 5 invoices . **Starter $16/mo (then $32)**: 20 invoices . **Standard $27/mo (then $54)**: unlimited invoices, 60-day cash flow forecast . **Premium $41/mo (then $82)**: 180-day forecast, project time tracking . **Best for**: firms where multiple people need access without per-seat fees.

- **[PayPal Invoicing](https://www.paypal.com/)**  
  **Free to use**—no setup costs or subscription fees; pay only when you get paid . **Features**: share invoices with links or QR codes, estimates that carry over to invoices, enable PayPal/Venmo/Pay Later/Apple Pay/cards/Pay by Bank (ACH), recurring series, automatic reminders on by default, batch invoices via CSV . **Best for**: businesses wanting free invoicing with broad payment method acceptance and no monthly fee.

- **[Square Invoices](https://squareup.com/)**  
  **Recurring payments are free**—send unlimited invoices and pay only **2.2% per card payment** online . **Two modes**: Recurring Payments with Card on File (automated billing for fixed amounts) vs. Repeat Payments (invoice repeat customers for variable amounts) . **Best for**: SMBs wanting free invoicing with simple recurring billing and low card processing fees.

- **[Invoice2go](https://invoice.2go.com/)**  
  **Subscription required**: Starter **$10.99**, Standard **$14.99**, Professional **$16.99**, Premium **$62.99** (in-app purchases) . **Features**: 8 professional templates, logo designer, estimates converted to invoices, online payments (Amex/Visa/Mastercard/Discover/PayPal/Apple Pay), automatic payment reminders, expense tracking with receipt photos, reports . **Best for**: mobile-first freelancers and contractors wanting an app-centric invoicing workflow.

- **[HoneyBook](https://www.honeybook.com/)**  
  **Clientflow platform**—invoices, proposals, contracts, scheduling, payments in one place. **Pricing**: Starter **$29/mo annual** ($36 monthly), Essentials **$49/mo** ($59), Premium **$109/mo** ($129) . **Features**: unlimited clients/projects, HoneyBook MCP for AI assistants, pass processing fees to clients, AI call recording add-on . **Limitations**: Starter has no workflow automations and only basic reporting; Essentials caps at 2 team members . **Best for**: event and service professionals wanting client management and invoicing unified.

## Open-Source GitHub Projects

- **[Invoice Ninja](https://github.com/invoiceninja/invoiceninja)**  
  **Source-available (Elastic License v2)** invoicing platform with **native Payment Links**—shareable URLs that let anyone buy without creating an invoice or client record first . **Payment Links**: mix one-time and recurring products in one link; set billing frequency, auto-billing, promo codes, and client self-service (upgrade/downgrade/cancel from portal); group links for plan upgrades; webhooks for subscription events . **Gateways**: **10+ native integrations** (Stripe, PayPal, Square, Authorize.net, Braintree, GoCardless, etc.) . **Features**: invoices, quotes, recurring billing, expense tracking, time tracking, projects, purchase orders, client portal, REST API, webhooks, email integration, first-party mobile app . **Best for**: self-hosters wanting the most complete open-source invoicing platform with native payment gateway integrations and Payment Links.

- **[Beast Invoices](https://wordpress.org/plugins/beast-invoices/)**  
  **WordPress-native invoicing**—create professional invoices, collect payments, and manage clients without an external SaaS account . **Free features**: invoices/customers, line items with tax/discounts, **secure public invoice/payment pages**, bank transfer/manual payment/crypto/P2P instructions, Payment Verification Center, PDF generation, smart payment references, CSV export . **Pro add-on**: Stripe Checkout and PayPal Checkout gateways with webhook confirmation, recurring billing, financial reports, dunning cadence, notification automation . **Best for**: WordPress sites wanting self-hosted invoicing with public payment pages and optional Pro gateway integrations.

- **[SolidInvoice](https://solidinvoice.co/)**  
  **Free forever** invoicing—turn approved quotes into invoices, add card and PayPal pay buttons, marks invoices paid automatically when money arrives . **Best for**: freelancers wanting free invoicing with embedded payment links and no subscription fee.

### Additional Strong Open-Source Options

- **Crater** — Open-source (AGPL-3.0) invoicing application built with Laravel—invoices, estimates, expenses, recurring invoices, basic reporting, customer portal . **Limitation**: **manual payment tracking only**—no native payment gateways . **Best for**: freelancers who handle payments separately (bank transfer/checks) and want a clean, simple interface.

**Frameworks for building custom systems**: For a **self-hosted invoicing platform with Payment Links and native gateways**, **Invoice Ninja** is the most complete option—10+ gateways, client portal, mobile app, and shareable checkout URLs . For **WordPress-native invoicing with public payment pages**, **Beast Invoices** provides a free core with optional Pro gateway integrations . For **free invoicing with card/PayPal pay buttons**, **SolidInvoice** offers a lightweight hosted or self-hosted path . For **simple invoicing without payment processing**, **Crater** provides a clean Laravel-based interface with manual payment tracking . **No open-source project bundles payment processing and tax compliance** the way Stripe or PayPal do—you connect your own gateways.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Payment links vs. invoicing vs. clientflow are distinct**: Stripe Hosted Invoice Page and PayPal Invoicing are **payment-focused invoicing tools**—they generate hosted payment pages . FreshBooks, Wave, and Zoho Invoice are **invoicing platforms** with broader accounting features . HoneyBook is a **clientflow platform**—invoices bundled with proposals, contracts, and scheduling . These solve different problems and are not interchangeable.
- **Stripe Invoicing charges two separate fees**: 0.4% (Starter) or 0.5% (Plus) **invoicing fee** on top of payment processing (2.9% + $0.30 domestic cards) . Generating the invoice in free Zoho Invoice and using Stripe only as payment gateway avoids the invoicing layer fee.
- **FreshBooks meters billable clients, not invoices**: Lite caps at 5 clients, Plus at 50, Premium unlimited—growing your client base forces a plan change regardless of work volume .
- **Invoice Ninja is source-available, not OSI open source**: Elastic License v2—self-hosting is permitted, but hosted connection requires Pro/Enterprise . Payment Links require a gateway configuration—Invoice Ninja does not process payments itself .
- **Crater does not process payments**: It tracks manual payments only—no native Stripe/PayPal gateway integration . Choose Invoice Ninja if clients need to pay online.

---

**Made for freelancers, small business owners, and developers evaluating online invoicing and payment link infrastructure.**  
Let's make invoicing choices more open, fee-transparent, and operationally honest.
