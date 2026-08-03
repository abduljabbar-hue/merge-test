---
description: >-
  A question-led learning path for understanding Wibeex, crypto exchange
  operations, and the systems behind them.
---

# Wibeex Engineering Academy

## Wibeex Engineering Academy

Build the product mental model before reading code.

This academy lets every team member answer product and engineering questions independently. It reduces tribal knowledge, repeated explanations, and inconsistent decisions.

### Goal

Enable new hires to understand the business, product, architecture, and engineering decisions without depending on senior developers.

### Who this is for

* Backend, frontend, mobile, QA, and DevOps engineers
* Product managers, designers, analysts, and support teams
* Any teammate who needs a shared exchange vocabulary

### Start here

Follow the modules in order. Each module starts with the questions a new hire asks during real work.

1. [**Understand crypto**](wibeex-engineering-academy/module-1-understanding-crypto.md) — Learn why blockchains, wallets, tokens, and networks exist.
2. [**Understand exchanges**](wibeex-engineering-academy/module-2-understanding-exchanges.md) — Learn how custody, deposits, withdrawals, trading, and internal ledgers work.
3. [**Understand Wibeex**](wibeex-engineering-academy/module-3-understanding-wibeex.md) — Connect the industry model to Wibeex’s product and business model.
4. [**Understand features**](wibeex-engineering-academy/module-4-understanding-product-features.md) — Follow each customer journey from purpose through support.
5. [**Understand the admin portal**](wibeex-engineering-academy/module-5-understanding-the-admin-portal.md) — See operational, compliance, and engineering workflows.
6. [**Understand backend architecture**](wibeex-engineering-academy/module-6-understanding-backend-architecture.md) — Trace requests, events, ownership, and data.
7. [**Understand infrastructure**](wibeex-engineering-academy/module-7-understanding-infrastructure.md) — Learn why each platform component exists here.
8. [**Troubleshoot safely**](wibeex-engineering-academy/module-8-troubleshooting-safely.md) — Investigate customer issues across product and system boundaries.
9. [**Apply engineering standards**](wibeex-engineering-academy/module-9-engineering-standards.md) — Ship changes that protect customers and financial integrity.

### One-week onboarding outcome

After one week, a new engineer should be able to explain:

* Why Buy, Deposit, Withdrawal, and Spot Trading are separate features.
* Why spot trades settle off-chain in the internal ledger.
* How a card purchase becomes an exchange balance.
* Which services, queues, databases, and APIs support a major flow.

{% hint style="info" %}
Organize every topic around the question it answers. Feature names are useful entry points, but questions create understanding.
{% endhint %}

### Your first week 🗺️

{% stepper %}
{% step %}
#### Day 1 — Learn the world

Read [crypto](wibeex-engineering-academy/module-1-understanding-crypto.md), then [exchanges](wibeex-engineering-academy/module-2-understanding-exchanges.md).

Draw this picture from memory:

`blockchain → deposit → Wibeex ledger → spot trade → withdrawal → blockchain`
{% endstep %}

{% step %}
#### Days 2–3 — Walk the customer stories

Use staging to follow registration, KYC, Deposit, Withdrawal, Buy/Sell, Spot, and Launchpad.

At every screen, ask: **What does the customer believe happened?**
{% endstep %}

{% step %}
#### Day 4 — Follow the machinery

Trace one customer action through the API, database, worker, provider, and notification.

At every handoff, ask: **Who owns the truth now?**
{% endstep %}

{% step %}
#### Day 5 — Make one safe change

Choose a small supervised change. Test retries, duplicate events, permissions, and audit visibility.
{% endstep %}
{% endstepper %}

### The golden question

Before changing financial code, answer these three questions:

1. **When does ownership change?**
2. **Which system is authoritative?**
3. **What prevents the change from happening twice?**
