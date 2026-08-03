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
