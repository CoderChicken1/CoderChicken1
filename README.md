### Hey there 👋

**I'm Kha** — a fullstack developer from Vietnam, now building **LLM agents and RAG systems** for retail.

🤖 **Currently:** [**product-advisor-agent**](https://github.com/CoderChicken1/product-advisor-agent) — a Vietnamese electronics advisor agent (LangGraph, tool calling, RAG) with a ground-truth eval set: retrieval hit@1 **0.702 → 0.912**.

By day, I build internal ERP systems for a retail chain, which is a fancy way of saying: if I get a line wrong, it's not the layout that breaks, it's someone's stock count and someone's money.

Most of my days look like this: take a spec from the BA, turn it into a schema, write the API, build the screens, then walk it through review, QC and go-live. I do both ends, so I get to see what each decision actually costs.

- 💼 Fullstack dev on **9 internal systems** — ERP core, integration gateway, HR, dealer portal, member app
- 🧾 **460+ merge requests** shipped, from one-line hotfixes to multi-phase modules
- 🏭 I spend a lot of time on concurrency — many stores writing to one warehouse means transactions, locks and race conditions are a daily thing
- 🔗 I like the plumbing: gateways, webhooks, scheduled sync jobs, the parts where systems talk to each other
- 📐 I work from specs and I push back when they have holes — then write the decision into the commit
- 💬 Ask me about **inventory correctness**, **spec-driven development**, or **NestJS + TypeORM at scale**

### What I work on

| Area | What I built |
|---|---|
| **Trade-in** | Trade-in programs, valuation slips, device grading and final buy price, bulk price updates, slip lifecycle with staff action logs, customer notifications, sync to the member app |
| **Retail & Orders** | Orders, retail and wholesale invoices, pre-orders, bulk status changes, refunds and over/under payment reconciliation, Excel order import |
| **Inventory** | IMEI and chassis/engine/serial tracking, stock in/out/transfer, stock counts, minimum stock levels with alerts, stock sync |
| **Warranty & Repair** | Repair slip lifecycle, a separate warehouse for customer-owned devices, cross-store slips, stock integrity reconciliation |
| **Vehicle Insurance** | Versioned regional fee schedules, matrix-style pricing groups, a traceable amendment flow, reconciliation reports, accounting config |
| **Asset Management** | Allocation / recovery / transfer with multi-level approval, maintenance, QR-based stock counts, disposal, depreciation, restock suggestions |
| **Promotions** | Voucher programs and voucher grouping, coupons, gift accessory bundles, copy and lock/unlock, validity checks at point of sale |
| **Finance & Accounting** | Expense approval slips, cash in/out, credit card debt, card payments, chart-of-accounts sync, multi-term installments |
| **Access Control** | Auth, role-based permissions, permission CRUD, user–store relationships, guards at both screen and field level |
| **Integrations** | API gateway for the website and e-commerce marketplaces (order webhooks), scheduled sales and stock sync to dealer systems, CMS content sync, customer lookup API for CRM/chatbot, partner digital-service activation |
| **Membership & Affiliate** | Member tier captured at purchase time, transaction history in the mobile app, affiliate and affiliate-product management |
| **Support & Ops** | Customer-service call status tracking, permissions around order cancellation reasons, ops alerts to internal chat, filtered Excel export on just about every module |
| **Document Printing** | K80/A4/A6 receipt templates, IMEI labels, bulk printing, per-brand store templates |

### Stuff I'm proud of

**The insurance module.** I designed the whole fee-schedule lifecycle — Draft → Pending → Active — with a constraint that two schedules can never overlap in the same region. The part I like most is the **amendment flow**: you can correct a number that's already been locked in, and the original still keeps its own trail.

**Asset management.** Shipped in phases, from plain CRUD up to QR stock counts on mobile. Along the way I found a lot-based **original-cost calculation that was off by 15–25×** — it had been quietly wrong through several earlier phases.

**Trade-in.** The area I've spent the longest on. Device grading criteria, final buy price pulled from the actual stock-in slip, staff action logs so you can trace who valued what, and push notifications so customers know where their slip stands.

**The integration gateway.** Order webhooks from e-commerce marketplaces, IMEI line splitting for web orders, and CMS sync status tracking with a retry cronjob for the ones that fail.

**Repair inventory.** A separate warehouse for devices customers bring in from outside, wired into the repair slip lifecycle, plus a reconciliation job that grades findings by severity so ops knows what to fix first.

**Inventory correctness.** I've chased down a lot of stock drift caused by concurrent writes — putting transactions where they belong, blocking conflicting updates, and dealing with `lock wait timeout` and connection pool exhaustion.

### Things I code with

```
Backend    NestJS · TypeORM · Express · Sequelize · BullMQ · node-cron · JWT · Swagger
Frontend   React · Next.js · Vue · TanStack Query · Redux Toolkit · Zustand · Ant Design · Vuetify · Tailwind
Data       MySQL · PostgreSQL · Redis
Also       ExcelJS for reports · webhooks & sync jobs · internal chat integrations · GitLab CI
```

### About the repos here

My day job lives on a private company GitLab, so none of it is public. What you see on this profile is **personal and learning work**, mostly from 2023–2024 — I keep it around as a timestamp, not as a sample of where I am now.

The one worth a look: [**product-advisor-agent**](https://github.com/CoderChicken1/product-advisor-agent) — an LLM agent for electronics retail, with every number in its README measured and reproducible. Also: [**my-portal**](https://github.com/CoderChicken1/my-portal) (Next.js 15, Tailwind v4, shadcn/ui).

<br>

<a href="mailto:hokha714@gmail.com">
  <img src="https://img.shields.io/badge/Email-say%20hi-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
</a>
