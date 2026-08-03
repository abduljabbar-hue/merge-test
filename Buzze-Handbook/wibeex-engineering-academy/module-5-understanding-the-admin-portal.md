---
description: How operational, support, and compliance teams manage exchange activity.
---

# Module 5: Understanding the admin portal

## Understanding the admin portal

Admin features affect customers, funds, and compliance. Document them from each operating perspective.

### Questions this module answers

* Why does an operator need this capability?
* What can the operator change or approve?
* Which audit trail, permission, and customer impact follow?

### Required admin feature structure

#### Operational perspective

Explain the workflow, expected outcome, and escalation owner.

#### Compliance perspective

Define the review trigger, required evidence, decision authority, and audit record.

#### Engineering perspective

Map the API, authorization, data changes, background work, and observability signals.

### Admin areas to document

* User management and account state
* KYC, AML, sanctions, and transaction reviews
* Asset, market, fee, and limit configuration
* Deposit, withdrawal, and support operations

{% hint style="warning" %}
Never document privileged actions without their approval controls, audit requirements, and rollback path.
{% endhint %}

### The admin portal is the control room 🎛️

The customer app helps people self-serve. The admin portal helps authorized teams investigate, configure, approve, and reconcile.

It is not a second customer app. Every action needs role-based permission and an audit record.

### Map of the control room

{% columns %}
{% column %}
#### 👤 Customers and compliance

* **Users:** account status, sessions, and support context.
* **KYC and countries:** eligibility and compliance outcomes.
* **Roles:** least-privilege access for staff.
{% endcolumn %}

{% column %}
#### 💰 Money and markets

* **Currencies and markets:** assets, pairs, precision, limits, and availability.
* **Deposits and withdrawals:** transaction state, fees, TxIDs, and exceptions.
* **Buy/Sell and Launchpad:** provider orders and sale lifecycle.
{% endcolumn %}
{% endcolumns %}

### The pause-before-click checklist ✋

Before an admin changes anything, they should know:

1. Does this change **money**, **access**, or **configuration**?
2. Which customers and downstream services will it affect?
3. Is the current state correct and the permission sufficient?

After the action, retain the actor, reason, timestamp, old value, and new value. High-risk financial actions may require a second approver.

### One admin investigation story

**Customer says: “My deposit is missing.”**

```
Find customer + TxID → check network and explorer → check confirmations
→ check deposit record → check ledger event → escalate with evidence
```

The operator investigates. They do not manually credit funds without an approved procedure.

### Configuration has a blast radius

Disabling a blockchain can stop deposits and withdrawals. Changing a market can reject orders. Changing an access rule can block a customer journey.

Document the blast radius, rollback, owner, and audit requirement beside every privileged control.
