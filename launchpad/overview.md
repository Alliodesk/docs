# 🪙 Overview

The Alliodesk Launchpad is a fair-launch bonding curve on Stellar. Anyone can launch a coin, anyone can trade it on the curve, and when the curve raises its target the liquidity moves into a **Soroswap** pool that is **locked forever**. A coin is paired with **XLM** or **USDC**.

**Where:** the **Launch** tab.

## How it works

1. **Launch.** A creator sets a name, ticker, image, description, links, the pair asset, an optional developer buy, an optional creator tax and whether fees are shared with holders. Launching costs a **10 XLM** fee.
2. **Curve trading.** Anyone buys and sells on the curve. The price rises as the curve fills. A **1%** curve fee, the creator tax (if any) and a steep, fast-decaying **early-buy tax** in the first 20 seconds apply.
3. **Curve full.** The buy that brings the raised amount to the threshold completes the curve. Anything it paid beyond what the curve needed isn't taken.
4. **Graduation.** Alliodesk graduates the coin within a few minutes, or anyone can do it at once and pay only the network fee. The raised funds and the matching coins seed a Soroswap pool at the curve's final price, the position is locked forever, and the leftover supply is burned.
5. **Pool trading.** From then on the coin trades in **Swap** like any other token.

## The numbers

| Parameter               | Value                                                                                                                     |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Supply per coin         | 1,000,000,000 at launch                                                                                                   |
| Launch fee              | 10 XLM                                                                                                                    |
| Curve fee               | 1%                                                                                                                        |
| Creator tax             | 0% to 10%, chosen at launch in 0.25% steps. Curve trades only.                                                            |
| Early-buy tax           | 98% → 25% → 3% → 0.3% in 5-second steps after launch, then 0. Buys only.                                                  |
| Curve fee split         | 50% Alliodesk / 50% creator (or holders, with fee sharing on)                                                             |
| Sold on the curve       | About 68.4% of supply                                                                                                     |
| At graduation           | About 21.6% of supply goes into the pool. The remaining 10% or so is burned, so supply after graduation is about 900M.   |
| Price at graduation     | About 10× the launch price                                                                                                |
| Slippage on curve trades | Fixed at 1%                                                                                                              |
| Pool fee after graduation | 0.3% (Soroswap). What Alliodesk's locked liquidity earns is split 50% Alliodesk / 50% creator or holders.                    |

### Graduation thresholds on testnet

| Pair asset | Raised on the curve to graduate | Graduates on |
| ---------- | ------------------------------- | ------------ |
| XLM        | 4,324.55532 XLM                 | Soroswap     |
| USDC       | 43.2455532 USDC                 | Soroswap     |

The app always shows the live threshold for the pair you pick: _"Graduates to a Soroswap pool, liquidity locked forever, once the curve raises X."_

## The Launch board

* **Graduated**: coins that cleared the graduation threshold.
* **Explore**: coins still climbing toward graduation.
* Each card shows the coin's image, name, ticker, market cap and an **N% to graduation** bar.
* **Search coins** by name or ticker.
* Toolbar: **My Launchpad** (your holdings, launches and claims) and **New Launch**.

## Lifecycle

| Phase                  | What it means                                                                                                                                             |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **On its curve**       | Bought and sold on its Launch page.                                                                                                                       |
| **Graduating**         | The curve is full. It graduates into its pool within minutes. Nothing trades until it does.                                                               |
| **Graduation delayed** | Graduating failed or took too long. Retries, then a fallback venue, then refunds follow. See [Graduation](graduation.md).                                 |
| **Graduated**          | The pool is live and locked. Trade it in Swap.                                                                                                            |
| **Refund mode**        | Graduation didn't happen in time. Every holder can give coins back for the same fixed amount per coin, with no fees.                                      |

## Coins on the retired launchpad

Coins from Alliodesk's first Stellar launchpad are marked **Retired**. One still on its curve can be **sold but not bought**, and its creator fees can still be claimed. They're listed in their own section of My Launchpad.

## What Alliodesk can and cannot do

* **Cannot** withdraw locked liquidity. Nobody can.
* **Cannot** change a live launch's fees. Each launch keeps the fees and waiting times it was launched with.
* **Can** pause new launches. Coins already launched keep trading.
* **Can** switch a launch to refunds 7 days after its graduation was delayed. After 30 days anyone can.
* **Can** propose a new fee recipient for a coin. The current recipient gets 3 days' notice and can veto it. See [Creator Fees & Holder Rewards](fees-and-rewards.md).

Next: [Launch a Coin](launch-a-coin.md), [Trading on the Curve](trading-on-the-curve.md), [Graduation](graduation.md), [Creator Fees & Holder Rewards](fees-and-rewards.md).
