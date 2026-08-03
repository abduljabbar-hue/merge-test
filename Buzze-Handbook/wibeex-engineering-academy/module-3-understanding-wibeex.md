---
description: The Wibeex business model, product boundaries, and shared domain language.
---

# Module 3: Understanding Wibeex

## Understanding Wibeex

Use this module to connect exchange fundamentals to Wibeex decisions.

### Questions this module answers

* Which customer problems does Wibeex solve?
* Where does Wibeex custody assets, and where does a blockchain custody assets?
* Which product capabilities serve each customer journey?

### Business model

Document each revenue source, eligible customer segment, market, and compliance boundary. Link each statement to its approved policy or product owner.

### Product map

Describe each capability through its purpose:

* **Buy and sell:** Convert an asset using a quoted price and supported payment method.
* **Deposit and withdrawal:** Move assets between Wibeex and external networks.
* **Spot trading:** Trade supported markets through the exchange order book.
* **Launchpad:** Define its customer purpose, eligibility, allocation, and settlement rules.

### Shared product questions

For every capability, answer:

1. Which customer problem does it solve?
2. Who can use it, and under which conditions?
3. What balance, ledger, and network changes occur?

{% hint style="warning" %}
Financial behavior must be documented from approved product rules. Do not infer limits, fees, eligibility, or compliance controls from code alone.
{% endhint %}

### The Wibeex promise 🤝

Wibeex gives customers one place to access crypto. It combines identity checks, custody, markets, payment partners, and support.

That convenience has a responsibility: every financial action needs clear rules, accurate records, and a safe recovery path.

### A customer’s day at Wibeex

```
Create account → verify identity → fund account → use a product → view history
```

Each arrow has rules. A customer may need an approved country, verified identity, sufficient funds, or an enabled asset and network.

### Shared language

| Say this     | Meaning                                                           |
| ------------ | ----------------------------------------------------------------- |
| **Currency** | Wibeex’s product representation of an asset, such as BTC or USDT. |
| **Market**   | A tradable pair, such as BTC/USDT.                                |
| **Ledger**   | The authoritative internal record of debits and credits.          |
| **Custody**  | Safeguarding and controlling assets or keys.                      |
| **KYC**      | Identity verification that can control product access.            |

### Why fintech feels different

In e-commerce, an order can often be refunded. In an exchange, an on-chain transfer may be irreversible.

Treat a balance change as a financial event, not a profile update. Keep an audit trail. Assume providers, chains, and queues can delay or retry.

{% hint style="danger" %}
Never “fix” a financial record by guessing. First identify the source of truth, approved procedure, and audit requirement.
{% endhint %}

### What must be verified locally

This academy explains the shared model. Confirm current Wibeex limits, fees, supported countries, feature availability, providers, and approval rules with the approved product configuration and owners.
