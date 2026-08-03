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
