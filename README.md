# Salim Willshire

**Data engineer and full-stack developer** · Birmingham, UK

I build the software that sits between a business's operational systems and the people who run it on the numbers: ERP and ordering platforms, integration pipelines, reconciliation, and financial reporting. I came to engineering from finance, so I tend to start from the business problem and work back to the schema.

Founder of [Forge Analytics](https://forge-analytics.co.uk), a managed data service for food, hospitality and retail businesses. Product Data Analyst at Cygnet Health Care.

[LinkedIn](https://www.linkedin.com/in/salim-willshire) · [forge-analytics.co.uk](https://forge-analytics.co.uk) · [hello@forge-analytics.co.uk](mailto:hello@forge-analytics.co.uk)

---

## What I work on

- **Operational software.** Multi-tenant ERP, B2B ordering portals and back-office tools that sales, warehouse and finance teams use every day.
- **Data platforms.** Incremental ELT from SaaS APIs into PostgreSQL and Snowflake, dbt models, and reconciliation between systems that should agree but often don't.
- **Integrations.** Accounting, inventory, EPOS, payments, messaging and telematics APIs, with retry-safe writes and syncs that recover on their own.
- **Financial and commercial analytics.** Credit control, cash forecasting, pricing and margin, and Power BI reporting for leadership teams.

Most of this work is in wholesale food distribution, where I ran the data and BI function before building the systems themselves.

---

## Selected work

Client and product work is in private repositories, so the descriptions below are kept general. I'm happy to walk through the code and architecture on a call.

### ForgeOS · cloud ERP for food distributors

`Python` `FastAPI` `PostgreSQL` `Next.js` `TypeScript` `Vercel` `Neon`

A multi-tenant SaaS ERP for distributors, wholesalers and cash-and-carry businesses: stock, sales orders, purchasing, warehouse, dispatch and finance. It's designed to replace an off-the-shelf inventory system for a UK food wholesaler, which is its first customer. In active development.

<details>
<summary><b>Engineering notes</b></summary>
<br>

- **Tenant isolation in the database.** PostgreSQL row-level security on every table. The application role can't bypass it, and a test fails the build if a new table is missing its policy.
- **Inventory as an append-only ledger.** Immutable stock movements with batch, expiry and stock status. Balances are updated in the same transaction, and CHECK constraints refuse negative or over-allocated stock when orders run at the same time.
- **Modular monolith.** Each module has its own schema and package. Pricing, numbering, stock reservation, audit and outbox writes happen in one transaction.
- **Safe to retry.** Every write takes an idempotency key. A transactional outbox drives two-way sync with the accounting system.
- **Purchase-to-pay.** Landed cost (freight and duty), weighted-average costing, supplier invoices matched to receipts within price and total tolerances, goods received not invoiced, and revaluation when prices or freight change.
- **Tested against real PostgreSQL.** About 375 tests run in GitHub Actions. Architecture decisions are recorded as ADRs, and the docs keep what's built separate from what's only designed.

</details>

### B2B trade ordering portal

`Next.js` `React` `TypeScript` `PostgreSQL` `Drizzle` `Stripe`

A self-service ordering portal for a wholesaler's trade customers: catalogue, quick order, saved lists, reorders, invoices and card payments, plus staff tools for account management. It can be branded for each client.

<details>
<summary><b>Engineering notes</b></summary>
<br>

- **Pages never wait on the ERP.** Products, price rules, stock, customers and orders are mirrored into PostgreSQL. Webhooks, interval syncs and fingerprint checks keep the mirror current, and a verification script compares every customer-by-product price against the source system.
- **Swappable back end.** Both ERP integrations sit behind one interface, and each deployment picks one with a single setting.
- **Server-side pricing.** The browser only sends product codes and quantities. Prices, VAT and product visibility are worked out on the server for the signed-in customer.
- **Payments.** Card authorisation at checkout and capture on dispatch, reconciled to the accounting ledger.
- **White-labelling.** Branding, fonts and logos are set per client. Uploads are checked by their bytes, and branding files are served under a no-script Content Security Policy.
- **Staff tooling.** Visibility rules by product, category or customer type, audited "view as customer", and an activity log.

</details>

### Credit control and data quality platform

`Python` `dbt` `PostgreSQL` `GitHub Actions` `Next.js` `Playwright`

A data pipeline and web app that a finance team uses every day to collect debt and clear data problems between an inventory system, an EPOS system and the accounting ledger.

<details>
<summary><b>Engineering notes</b></summary>
<br>

- **Incremental ELT.** Hourly runs pull from three SaaS APIs (OAuth 2.0, rotating refresh tokens) into PostgreSQL. More than 50 dbt models build a ranked chase list, open items, unallocated cash and reconciliation outputs.
- **Reconciliation as a work queue.** Documents are matched across systems, and every difference becomes a typed exception with an owner, a severity and a £ value. Exceptions close themselves once the source data is fixed.
- **Cash collection forecasting.** Forecasts come from each customer's conditional payment-lateness distribution, with labelled fallbacks, promises to pay and working-day calendars. It's transparent statistics that a finance team can check, not a black-box model.
- **Pricing analytics.** Cost-change and minimum-margin alerts, price elasticity by product group (two-way fixed effects), and test-versus-control price experiments.
- **Controls.** A least-privilege database role, an append-only activity log, a full audit trail, and an end-to-end browser test that covers every user role.

</details>

### Sage 50 customer ordering portal

`Next.js` `TypeScript` `PostgreSQL` `C#` `.NET` `ODBC`

A customer ordering portal for businesses that run Sage 50 on-premises. Customers see their own prices and order online, and the orders go back into Sage.

<details>
<summary><b>Engineering notes</b></summary>
<br>

- **No inbound access.** A .NET Windows service reads Sage over ODBC and only makes outbound HTTPS calls, so no firewall ports are opened and Sage is never exposed to the internet.
- **Staged, validated sync.** Every sync lands in staging tables and is checked before it goes live, including a check for unexpected shrinkage. A partial read is rejected and the site keeps the last good data.
- **Customer pricing.** Prices follow Sage's own order of precedence: special prices, then price lists, then account discount and quantity breaks.
- **Order hand-off.** Orders return to Sage through an import tool or a CSV export, with a hand-off that survives a crash.

</details>

### Earlier: data and BI at UK Original Foods

`Power BI` `DAX` `SQL` `C#` `Power Automate`

I led the data and BI function while revenue grew from £1M to £6M. I built customer behaviour models, automated reporting, and a C# application with embedded AI analytics that halved reporting time.

### Public repositories

| Repository | What it is |
|---|---|
| [Python-TruTrak](https://github.com/Salim-Willshire/Python-TruTrak) | Pulls vehicle tracking data from a telematics API and exports it to CSV for Power BI |
| [melanies_smoothies](https://github.com/Salim-Willshire/melanies_smoothies) | A Streamlit app on Snowflake, built in Snowflake's Data Application Builders workshop |
| [Python](https://github.com/Salim-Willshire/Python) | A price-retrieval prototype using Requests and BeautifulSoup |

These are small, early pieces. The systems above are where most of my work is.

---

## Technical skills

| Area | Current | Previously used |
|---|---|---|
| Languages | Python, SQL, TypeScript, C# | DAX |
| Back end and APIs | FastAPI, Pydantic, SQLAlchemy Core, Next.js server actions and route handlers, .NET worker services, REST, webhooks, OAuth 2.0 | |
| Front end | React, Next.js, Tailwind CSS | Streamlit |
| Databases | PostgreSQL (row-level security, constraints, SQL migrations), Neon, Drizzle ORM | Snowflake, SQL Server |
| Data engineering | dbt, Python ELT, scheduled pipelines on GitHub Actions | Azure Data Factory |
| BI and analytics | Power BI, dimensional modelling, statistical forecasting | Power Automate |
| Cloud and DevOps | Vercel, Neon, Docker, GitHub Actions CI | Azure DevOps, Google Cloud |
| Testing and quality | pytest against real databases, Playwright, Ruff, ESLint | |
| Integrations | Xero, Unleashed, Sage 50, Stripe, Lightspeed, WhatsApp Business | TruTrak |

**Next on the roadmap:** React Native for handheld warehouse scanning, and OIDC single sign-on.

---

## How I build

- **Put the rules that must never break in the database.** Tenant isolation, non-negative stock and append-only ledgers are enforced by PostgreSQL, so they don't rely on every query being written correctly.
- **Start with a monolith.** Clear module boundaries and one transaction are worth more than a distributed system that nobody asked for.
- **Make every write safe to retry.** Use idempotency keys and an outbox, and reconcile afterwards.
- **Reconcile; don't assume.** When two systems should agree, check that they do, and make each difference someone's job to fix.
- **Prefer methods people can check.** A finance team should be able to follow how a forecast or a price recommendation was reached.
- **Write decisions down.** Keep short decision records, and documentation that says what is built and what is only planned.

---

## Working together

**Businesses:** [Forge Analytics](https://forge-analytics.co.uk) connects the systems you already run, cleans and joins the data, and gives you a managed dashboard. Bespoke software and integrations are available too.

**Engineering roles and collaboration:** contact me on [LinkedIn](https://www.linkedin.com/in/salim-willshire).
