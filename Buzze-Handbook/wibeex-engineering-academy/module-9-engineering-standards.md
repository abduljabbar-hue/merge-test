---
description: Practices that protect customers, financial records, and reliable delivery.
---

# Module 9: Engineering standards

## Engineering standards

Financial systems need explicit correctness, traceability, and operational ownership.

### Questions this module answers

* What must remain correct when this change fails halfway?
* How can another engineer trace this decision later?
* Which controls protect customer funds and sensitive data?

### Standards to document

#### Financial integrity

Define idempotency, state transitions, reconciliation, precision rules, and audit requirements for each financial flow.

#### Security and privacy

Define authorization, secrets handling, sensitive-data access, logging boundaries, and review requirements.

#### Delivery and ownership

Define testing, rollout, monitoring, rollback, incident ownership, and documentation updates.

### Definition of done

A financial feature is complete when its business rules, failure behavior, operational signals, and support path are documented alongside its implementation.

### Build the glossary

Maintain a shared glossary for domain terms. Start with AML, KYC, asset, market, wallet, confirmation, gas, sweep, on-chain, off-chain, maker, taker, and settlement.

### The fintech engineering mindset 🛡️

An e-commerce bug might affect a cart. A fintech bug can affect customer money, access, or regulatory obligations.

Design for partial completion:

```
Payment succeeds → callback is delayed → customer UI is stale
```

This is a normal distributed-system state. The solution is durable records, clear state transitions, reconciliation, and honest customer status.

### Four rules for every financial change

#### 1. Change money once

Assume requests, jobs, and webhooks can repeat. Idempotency means the same business event cannot credit or debit twice.

#### 2. Keep the trail

Record financial and privileged actions with the actor, reason, identifier, timestamp, and state transition.

#### 3. Protect the reservation

Separate available, locked, and total balance. Lock funds before work that could otherwise double-spend them.

#### 4. Trust the right source

Use the ledger for internal balances, the blockchain for external transfers, and the provider for its own workflow state.

### Definition of done ✅

Before shipping, confirm:

* The happy path and rejected inputs work.
* Retries, duplicates, partial failure, and concurrency are tested.
* Authorization, sensitive logging, and audit records are reviewed.
* Monitoring, rollback, support guidance, and documentation are ready.

### Small glossary

**Available balance** — funds a customer can use now.\
**Locked balance** — funds reserved for an order, withdrawal, or commitment.\
**Reconciliation** — compare systems to find mismatches.\
**Webhook** — an external callback about an asynchronous event.\
**RBAC** — role-based access control for staff permissions.
