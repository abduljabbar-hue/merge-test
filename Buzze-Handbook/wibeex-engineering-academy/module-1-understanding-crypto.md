---
description: The concepts behind blockchains, assets, wallets, and networks.
---

# Module 1: Understanding crypto

## Understanding crypto

Start here if you are new to financial systems or crypto products.

### Questions this module answers

* What problem does cryptocurrency solve?
* What is the difference between a blockchain, coin, token, and currency?
* What makes a blockchain transaction valid?

### Learn in this order

#### What is a blockchain?

A blockchain is a shared, append-only transaction record. Network participants validate transactions using agreed rules.

#### What is a coin or token?

A **coin** is native to its blockchain. It usually pays network fees. A **token** is issued on an existing blockchain through a smart contract.

#### What is a wallet?

A wallet manages credentials that authorize asset movement. An address identifies a destination. A private key authorizes signing and must remain secret.

#### What is an EVM network?

An EVM-compatible network runs Ethereum-style smart contracts. Non-EVM networks use different transaction formats, tooling, and address rules.

### Questions to answer for every supported network

* Which asset pays its network fee?
* Is the network EVM-compatible?
* Which confirmation rule makes deposits available?
* Where can staff inspect a transaction or address?

### Continue learning

Next, learn [how exchanges work](module-2-understanding-exchanges.md).

### A tiny story: Mia sends USDT ✉️

Mia has USDT on another app. She selects **USDT on Tron**, then copies her Wibeex address.

The Tron network records her transfer. Wibeex waits for its confirmation rule. Only then can Wibeex credit Mia’s internal balance.

```
Mia's wallet  →  Tron blockchain  →  Wibeex deposit address
                                      ↓ confirmations
                                   Wibeex balance
```

The same `USDT` label can exist on several networks. A USDT transfer on Ethereum is not a USDT transfer on Tron. Check the network and token contract every time.

### The crypto picture book 🎨

{% columns %}
{% column %}
#### 🧱 Blockchain

A public, shared record of transactions.

Each transfer has a hash, fee, block, and confirmations.
{% endcolumn %}

{% column %}
#### 🪙 Coin and token

A **coin** is native to a network. It pays fees.

A **token** lives in a network program. Sending it still needs the native coin.
{% endcolumn %}
{% endcolumns %}

{% columns %}
{% column %}
#### 📬 Address

An address is like a public mailbox. It receives assets.

Anyone can inspect it on an explorer.
{% endcolumn %}

{% column %}
#### 🔐 Private key

A private key signs spending requests.

It must never appear in code, logs, tickets, or chat.
{% endcolumn %}
{% endcolumns %}

### EVM and non-EVM: similar idea, different roads

EVM chains use Ethereum-style smart contracts and tooling. Ethereum, BNB Chain, Polygon, and Arbitrum are common examples.

Bitcoin, Solana, and Tron use different transaction rules. Do not reuse address validation, signing, decimals, or token logic across networks without verification.

{% hint style="warning" %}
For token transfers, keep the network’s native coin available for fees. ETH, TRX, or BNB may pay gas even when the customer sends USDT.
{% endhint %}

### Explorer checklist 🔎

Search an approved explorer using a transaction hash or address. Check:

* **Network and token contract** — confirms the actual asset.
* **From, to, and amount** — confirms the intended movement.
* **Status, fee, and confirmations** — confirms progress toward finality.

### Words to remember

* **On-chain:** Recorded on the public blockchain.
* **Off-chain:** Recorded inside Wibeex systems.
* **Sweep:** Move deposits from many addresses into an operational wallet.
* **Reorg:** A chain-history change affecting recent confirmations.
