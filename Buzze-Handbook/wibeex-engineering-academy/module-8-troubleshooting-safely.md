---
description: A consistent investigation model for customer and operational incidents.
---

# Module 8: Troubleshooting safely

## Troubleshooting safely

Start with the customer impact. Preserve financial integrity while you investigate.

### Investigation path

1. **Customer report** — Capture account, asset, network, amount, timestamps, and reference IDs.
2. **Possible causes** — Separate user input, policy, provider, blockchain, and internal-system causes.
3. **Evidence** — Check approved logs, records, API responses, queue state, and blockchain explorers.
4. **Resolution** — Apply the approved correction or escalate with the evidence collected.

### Questions every runbook must answer

* What customer-facing symptom appears?
* Which status transitions are expected?
* What must never be changed manually?
* Who owns the incident and escalation?

### Common investigation categories

* Missing, delayed, or rejected deposits
* Pending, failed, or delayed withdrawals
* Incorrect trading, quote, or balance display

{% hint style="danger" %}
Do not alter balances, transaction status, or compliance state without an approved procedure and audit trail.
{% endhint %}

### The safe-investigation story 🧭

Start with facts. Follow the state. Change nothing until the approved recovery path is clear.

```
Customer symptom → reference ID → authoritative system → internal record
→ workers and events → evidence → approved resolution
```

### Deposit not credited 📥

1. Collect the customer, asset, network, amount, address, and TxID.
2. Inspect the correct explorer and token contract.
3. Check address mapping, confirmation rules, and deposit state.
4. Check scanner, confirmation, and ledger workers.

Common explanations include a wrong network, insufficient confirmations, unsupported token, delayed worker, or failed ledger event.

### Withdrawal is processing 📤

1. Find the withdrawal ID and current state.
2. Check balance lock, address, limits, KYC, 2FA, and risk outcome.
3. Check wallet liquidity, native-fee balance, signer, node, and queue state.
4. If a TxID exists, inspect it on the explorer.

A TxID does not mean the transaction is final. It can remain unconfirmed due to network conditions.

### Spot order looks wrong ⚡

Check the market status, price and amount precision, minimum notional, available balance, and locked funds. Then inspect order state, fills, matching workflow, ledger entries, and realtime events.

An open limit order is not necessarily broken. It may simply have no compatible price.

### Provider Buy/Sell is pending 💳

Compare the internal order with the provider order. Check callback verification, delivery records, wallet history, and cancellation or refund status.

Do not equate “card charged” with “crypto credited.” These events can complete at different times.

### Escalate with a clean packet 📦

Include the customer reference, asset and network, amount, timestamps, internal IDs, provider IDs or TxID, current state, checks performed, and evidence links. Remove sensitive data.
