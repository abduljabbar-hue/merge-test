---
description: Why centralized exchanges exist and how customer funds move through them.
---

# Module 2: Understanding exchanges

## Understanding exchanges

An exchange provides custody, conversion, trading, and regulated access to digital assets.

### Questions this module answers

* Why do customers use a centralized exchange?
* Why are Deposit, Withdrawal, Buy, and Spot Trading different?
* What is the internal ledger, and why does it matter?

### Core model

#### Why do exchanges exist?

Exchanges simplify asset access. They provide liquidity, custody, payment methods, trading tools, and support.

#### What is a deposit?

A deposit brings assets into the exchange. It starts on an external blockchain and becomes available after required confirmations.

#### What is a withdrawal?

A withdrawal sends assets from the exchange to an external address. It requires risk checks, signing, broadcast, and confirmation monitoring.

#### Why is spot trading off-chain?

Spot trading changes balances inside the exchange ledger. Recording every match on-chain would be slower and more expensive.

#### What is a market?

A market defines a tradable pair, such as BTC/USDT. It differs from a currency or an asset because it defines an exchange rate.

### Key terms

* **Maker:** Places liquidity into the order book.
* **Taker:** Removes available liquidity.
* **Settlement:** Applies an executed trade to balances and history.

### Continue learning

Next, connect these concepts to [Wibeex](module-3-understanding-wibeex.md).

### The exchange is a station 🚉

Think of Wibeex as a secure station between the customer and many financial networks.

```
external wallet → Deposit → internal ledger → Spot → Withdrawal → external wallet
                                  ↑
                         Buy / Sell provider
```

The blockchain settles transfers across the station boundary. The internal ledger records what Wibeex owes each customer while assets are in custody.

### Five journeys, five different jobs

{% tabs %}
{% tab title="Deposit 📥" %}
The customer already owns crypto elsewhere.

They send it to Wibeex. The chain confirms it. Wibeex credits the ledger.

**Boundary:** external wallet → Wibeex.
{% endtab %}

{% tab title="Withdrawal 📤" %}
The customer moves crypto outside Wibeex.

Wibeex validates the request, locks funds, signs, broadcasts, and monitors the transfer.

**Boundary:** Wibeex → external wallet.
{% endtab %}

{% tab title="Buy / Sell 💳" %}
The customer converts between fiat and crypto through an on-ramp or off-ramp provider.

The provider's payment status and Wibeex's asset status can complete at different times.
{% endtab %}

{% tab title="Spot ⚡" %}
The customer exchanges balances already inside Wibeex.

The matching workflow and ledger settle this internally. A blockchain transaction is not created for every trade.
{% endtab %}

{% tab title="Launchpad 🚀" %}
The customer joins a configured token sale.

Eligibility, commitments, allocation, refunds, and distribution follow campaign rules.
{% endtab %}
{% endtabs %}

### Balance is not a wallet

**Balance** means the amount Wibeex owes a customer in its internal ledger.\
**Wallet** means custody infrastructure that holds or moves on-chain assets.

One operational wallet can support many customer balances. Available funds can be spent now. Locked funds are reserved for an open order, pending withdrawal, or commitment.

### Spot in one picture

```
Buy BTC/USDT
    ↓
Lock USDT
    ↓
Match with sell order
    ↓
Create trade and ledger entries
    ↓
Update balances, history, and order book
```

A market pairs a **base** asset with a **quote** asset. In `BTC/USDT`, BTC is the base asset. USDT prices it.

{% hint style="info" %}
A market order seeks immediate execution. A limit order sets the worst acceptable price and may remain open.
{% endhint %}
