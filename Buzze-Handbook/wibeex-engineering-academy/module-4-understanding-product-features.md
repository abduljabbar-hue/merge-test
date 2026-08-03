---
description: A question-led template for every customer-facing feature.
---

# Module 4: Understanding product features

## Understanding product features

Document features as customer problems and system flows. Do not stop at screens or endpoints.

### Required questions for every feature

#### Purpose and customer journey

* Why does this feature exist?
* Who uses it, and when?
* What does the customer see from start to finish?

#### Rules and outcomes

* Which eligibility, limits, fees, and statuses apply?
* Which failure states can occur?
* Which related features change the outcome?

#### Engineering and operations

* Which APIs, services, queues, and records are involved?
* Which events require monitoring?
* How does support investigate a customer report?

### Feature pages to create

Create one question-led page for each major capability:

* Buy and sell
* Deposit and withdrawal
* Spot trading
* Launchpad

### Deposit example outline

1. Why does Deposit exist?
2. When does a customer use it?
3. What happens before funds become available?
4. Why are confirmations required?
5. Where are funds and balances recorded?
6. How does support investigate a missing deposit?

Use the same outline for admin and customer journeys. Add verified screenshots and API links when available.

### The feature story format 📖

Every feature has two stories:

1. **Customer story** — what the person sees, expects, and can do.
2. **System story** — what validates, records, waits, and notifies.

Use the same visual sequence in every feature page:

```
Customer action → validation → saved state → async work → final state → notification
```

### Registration and KYC 👋

Registration creates a protected identity. Login proves a session. It does not automatically authorize a withdrawal.

KYC verifies identity through the configured provider workflow. Geographic eligibility can stop the journey before documents are submitted.

```
App → eligibility check → provider applicant → review → webhook → permissions updated
```

Make webhook processing idempotent. A repeated callback must not create repeated permissions or notifications.

### Deposit: crypto comes in 📥

```
Select asset + network → copy address → send externally → detect → confirm → credit balance
```

The customer needs the correct asset, network, address, minimum, and confirmation count. A successful transaction can still be pending while confirmations accumulate.

**Support clue:** Start with the TxID, network, token contract, destination address, and confirmation count.

### Withdrawal: crypto goes out 📤

```
Enter address + amount → security checks → lock funds → sign/broadcast → confirm → finalize
```

The system must validate available balance, address format, limits, and required security controls. Locking prevents the same balance from funding another action.

**Never allow:** a retry to broadcast or debit the same withdrawal twice.

### Buy and Sell: fiat meets crypto 💳

Buy starts with fiat and ends with crypto. Sell starts with crypto and ends with fiat. A configured provider handles parts of payment, pricing, or provider-side checks.

```
Wibeex creates session → customer completes provider flow → provider callback → history updates
```

A successful payment does not guarantee an immediate wallet update. Payment, delivery, blockchain settlement, callback delivery, and internal reconciliation are separate stages.

### Spot: exchange inside the ledger ⚡

```
Choose market → place order → reserve funds → match → settle trade → stream update
```

Orders can fill fully, partly, or not at all. A cancelled open order releases its unused reservation. Fees affect the received amount.

### Launchpad: join a sale 🚀

```
Check eligibility → commit funds → sale closes → allocate → refund/distribute → notify
```

The sale must define eligibility, schedule, caps, allocation, refunds, and distribution. Participation may be internal. Distribution can vary by implementation.

{% hint style="info" %}
For each feature, record its visible states. Then record the backend state transitions that produce them.
{% endhint %}
