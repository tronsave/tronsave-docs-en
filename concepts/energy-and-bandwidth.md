---
description: >-
  How TRON transactions use Bandwidth and smart-contract calls use Energy — and
  how renting resources can reduce transfer costs.
---

# Energy & Bandwidth

TRON transactions consume bandwidth; smart-contract calls also consume energy. An address can receive delegated energy, including rented energy, without staking its own TRX.

👉 **[Rent TRON energy on the TronSave market](https://tronsave.io/market)** — live prices for any amount and duration; the energy is delegated to your wallet, no staking needed.

## Energy

* **What it's for:** executing **smart contracts** — e.g. transferring USDT (a TRC‑20 token), interacting with a DEX, minting, etc.
* **How you get it:** by **staking TRX** (Stake 2.0), or by **renting** it on TronSave.
* **If you don't have enough:** the network **burns TRX** to cover the shortfall — this is what makes contract calls expensive.

> A single **USDT TRC‑20 transfer** needs about **64,285 Energy** when the receiver already holds USDT, and about **130,285 Energy** when it does not. (Approximate: the USDT contract's energy factor changes over time.)
>
> Without Energy, TRON burns **100 SUN per Energy unit** — about **6.4 TRX** per transfer to a wallet that holds USDT, about **13 TRX** to one that does not. Check your own numbers with the [TRON fee calculator](https://tronsave.io/tools/calculator).

## Bandwidth

* **What it's for:** covering the **byte size** of a transaction. Every transaction needs Bandwidth.
* **How you get it:** a small **free daily allowance** per account, plus staking TRX or renting.
* **If you don't have enough:** the network burns a small amount of TRX.

A USDT TRC-20 transfer typically uses approximately 345 Bandwidth points, counted separately from Energy. Check the current estimate before sending.

## Why rent instead of burn?

When your available resources are insufficient, TRON burns TRX to cover the shortfall. On TronSave you pay the **market rental rate** for rented resources. Renting TRON energy can reduce eligible transfer costs by up to 80%. Actual costs depend on the quote, duration and resources required.

|            | Burn TRX (no resources) | Rent on TronSave                      |
| ---------- | ----------------------- | ------------------------------------- |
| Cost basis | Protocol burn rate      | Market rental rate                   |
| Setup      | None                    | Place an order / hold a small balance |
| Best for   | One‑off, tiny usage     | Frequent transfers, bots, dApps       |
| One USDT transfer (receiver holds USDT) | \~6.4 TRX burned | Live quote on the [TRON energy market](https://tronsave.io/market) |

## Units

* Resources are counted in **Energy** / **Bandwidth** units.
* Prices are quoted in **SUN** per unit, where **1 TRX = 1,000,000 SUN**.
* For rentals **shorter than one day**, the price covers the whole rental. For **one day or longer**, it is a price **per day**: total = amount × price × number of days.

See the [Glossary](glossary.md) for all terms, and [Pricing & APY](pricing-and-apy.md) for how rental prices are set.

## Next steps

* [Rent TRON energy](https://tronsave.io/market) · [Fee calculator](https://tronsave.io/tools/calculator)
* [The Rental Model](rental-model.md) · [Order Types](order-types.md) · [Quickstart](../getting-started/quickstart.md)
