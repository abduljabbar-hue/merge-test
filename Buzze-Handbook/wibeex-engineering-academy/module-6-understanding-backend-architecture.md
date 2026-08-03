---
description: Trace product behavior across services, events, data, and external providers.
---

# Module 6: Understanding backend architecture

## Understanding backend architecture

Follow a user action end to end. Explain every handoff.

### Questions this module answers

* Which service owns this business decision?
* Which component performs work asynchronously?
* Where is the source of truth for balances and status?

### Document a flow as a sequence

Use this structure for every major journey:

1. Customer action and client validation
2. API request, authorization, and business validation
3. Synchronous response and persisted state
4. Published event and background consumers
5. External provider callback or network result
6. Ledger, history, notification, and realtime updates

### Service handbook template

Every service page must state:

* **Purpose:** The business capability it owns.
* **Does / does not:** Clear responsibility boundaries.
* **Dependencies:** Databases, queues, services, and providers.
* **Operations:** Owner, alerts, failure modes, and recovery path.

### Example boundary

A trade executor may apply matched trades, update balances, publish realtime events, and create history. It should not match orders, validate KYC, or process deposits unless its verified design says otherwise.

### A MERN developer’s bridge to Ruby 🌉

The biggest change is usually not Ruby syntax. It is learning relational data, durable workflows, and financial ownership.

| Familiar idea  | Typical Ruby/Rails idea          | Watch for                                                   |
| -------------- | -------------------------------- | ----------------------------------------------------------- |
| Express route  | Route and controller action      | Filters can add authentication and authorization.           |
| Mongoose model | ActiveRecord model               | Relations, transactions, locks, validations, and callbacks. |
| Queue worker   | Worker or AMQP consumer          | Messages can arrive more than once.                         |
| Promise flow   | Job, event, and state transition | Work often finishes after the HTTP response.                |

### Read code like a detective 🕵️

```
Start at the screen
        ↓
Find the API route
        ↓
Read authorization and input validation
        ↓
Find the service or model action
        ↓
Find the database transaction and state change
        ↓
Find published events and worker consumers
        ↓
Find WebSocket, history, notification, and admin visibility
```

### Reference architecture

Validate names and deployment details against current repositories and configuration.

```
Web / mobile client
        ↓
Gateway and authentication
        ↓
Exchange API
        ↓
Database + cache
        ↓
Queues and workers
        ↓
Wallet services / blockchain nodes / external providers
        ↓
WebSocket, notifications, and admin portal
```

### Who owns the truth? 👑

* **Internal balances and spot trades:** exchange database and accounting workflow.
* **External deposit and withdrawal facts:** blockchain plus the related internal record.
* **Provider payment and KYC stages:** provider state, mapped into Wibeex records.
* **UI:** a helpful view, never final financial authority.

### The repeat-safe rule

Queues and webhooks can delay, duplicate, or arrive out of order. Every money-changing consumer needs a unique business identifier.

Use a TxID, provider event ID, order ID, withdrawal ID, or idempotency key. Persist durable state and validate allowed transitions inside a database transaction.
