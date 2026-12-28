---
description: >-
  Common questions about pricing, Energy & Bandwidth, and buying resources on
  TronSave.
---

# FAQ

Answers to the questions we hear most often. For deeper background, see [Energy & Bandwidth](../concepts/energy-and-bandwidth.md) and the [Glossary](../concepts/glossary.md).

## Why is the price higher when buying with the bot than on the website?

There are two common explanations.

**Case 1 — Target address mismatch.** Double-check the **target address** in your order. Discrepancies in the target address can lead to price differences.

**Case 2 — Different matching strategy.** The bot and the website use different purchasing flows:

* On the **website**, you can set a price; matching depends on supply at that price.
* The bot uses the MEDIUM pricing strategy. Fulfilment depends on available supply and the order’s rules; check the quote and final order status.

Compare quotes for the same receiving address, resource amount and duration. Different pricing strategies and available supply can affect the quote.

{% hint style="info" %}
Use the website to set your price. On either channel, review the quote and check the final order status before using the resources.
{% endhint %}

## What are TRON Energy and Bandwidth?

TRON transactions consume bandwidth; smart-contract calls also consume energy. An address can receive delegated energy, including rented energy, without staking its own TRX.

* **Bandwidth** covers the byte size of a transaction. Sources include the free daily allowance, staking TRX and renting Bandwidth.
* **Energy** is used to execute smart contracts. You can stake TRX for Energy or receive delegated Energy, including rented Energy.

For a USDT TRC-20 transfer, estimate energy from the recipient’s current USDT balance—approximately 130,285 energy if it is zero or 64,285 if it is greater than zero, regardless of whether the address received USDT before—and check the current transfer estimate because requirements can change; bandwidth is separate. See [Energy & Bandwidth](../concepts/energy-and-bandwidth.md) for full details.

## How do I get Energy?

You can cover Energy requirements by burning TRX, staking TRX or renting Energy.

### Method 1 - Burn TRX

If your account does not have enough Energy for a smart-contract call, TRX is **automatically burned** to cover the Energy shortfall. Bandwidth is separate; renting Energy does not provide Bandwidth.

### Method 2 - Freeze (stake) TRX

Open the TRON resource management interface ([https://tronscan.io/#/wallet/resources](https://tronscan.io/#/wallet/resources)), choose the resource type you want, and enter the amount of TRX to freeze.

The Energy you obtain is calculated as:

```
Energy obtained = (frozen TRX / total network frozen TRX) × total network Energy limit
```

The allocation depends on your share of TRX staked for Energy across the network.

{% hint style="warning" %}
The 14-day withdrawal waiting period starts after unstaking is requested. Plan accordingly if you need liquidity.
{% endhint %}

### Method 3 - Buy Energy on TronSave

You can rent Energy through [TronSave](https://tronsave.io) without staking your own TRX. Renting TRON energy can reduce eligible transfer costs by up to 80%. Actual costs depend on the quote, duration and resources required. Check that the sending address has enough Energy and Bandwidth before transferring.

See [Order Types](../concepts/order-types.md) and the [Quickstart](../getting-started/quickstart.md) to get started.

## Next steps

* [Energy & Bandwidth](../concepts/energy-and-bandwidth.md) · [Order Types](../concepts/order-types.md) · [Glossary](../concepts/glossary.md)
