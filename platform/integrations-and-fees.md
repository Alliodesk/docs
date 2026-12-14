# 🧩 Integrations & Fees

This page lists what Alliodesk connects to and what each action costs on the Stellar testnet today.

## Integrations

| Integration       | Used for                                                                                   |
| ----------------- | ------------------------------------------------------------------------------------------ |
| **Soroswap**      | A swap venue, and the pool a launch graduates into.                                        |
| **Aquarius**      | A swap venue.                                                                              |
| **Stellar DEX**   | A swap venue: Stellar's built-in exchange.                                                 |
| **Blend**         | The lending pool behind Earn.                                                              |
| **Privy**         | The wallets behind Apple, Google and email sign-in.                                        |
| **Friendbot**     | Stellar's testnet faucet: 10,000 free test XLM, once per address.                          |
| **StellarExpert** | The block explorer the app's **View on StellarExpert** links open.                         |
| **News publishers** | CoinDesk, Cointelegraph, Decrypt, The Defiant and The Block: the headlines in News, from each publisher's own feed. |

## Fees at a glance

| Action                     | What you pay                                                                                                                              |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **Account setup**          | Nothing. Alliodesk pays the network fee.                                                                                                  |
| **Any other transaction**  | The Stellar network fee, in XLM. The review shows it as **Network fee**, about what it will cost.                                         |
| **Swap**                   | The venue's own pool fee, included in the quote. No Alliodesk fee.                                                                        |
| **Earn**                   | No Alliodesk fee. The rates come from Blend.                                                                                              |
| **Disperse**               | No Alliodesk fee. A long list is sent as several transactions, each with its own network fee.                                             |
| **Launch a coin**          | A **10 XLM** launch fee.                                                                                                                  |
| **Trade on a curve**       | A **1%** curve fee, the creator tax if the creator set one (0% to 10%), and an early-buy tax in the first 20 seconds after launch.        |
| **Trade a graduated coin** | The Soroswap pool's 0.3% fee, like any other swap. No creator tax.                                                                        |
| **Refund** (refund mode)   | No fees.                                                                                                                                  |

The launchpad's fees and who receives them are explained in [Creator Fees & Holder Rewards](../launchpad/fees-and-rewards.md).

## Network fees

* Each transaction's network fee comes out of your XLM. Swap shows it under the cards before you review, and the review shows it as **Network fee**. The figure is an estimate: the network sets each fee as its transaction is built, and on testnet nothing caps it.
* If your XLM can't cover the fee, the review says so before anything is signed and offers **Add XLM**.
* Your Recent Activity shows the fee each transaction paid, or **Fee paid by Alliodesk** for your account's setup.
* Portfolio totals them as **Network fees paid**.

## Stellar's minimum balance

Not a fee, but XLM you can't spend while it applies:

* **1 XLM** keeps your account open.
* **0.5 XLM** is held for each asset you enable. It's returned when you remove the asset.

The app shows this part of your balance as **locked**. When a swap enables the asset you buy, Swap says how much it holds, for example _"Enabling USDC holds 0.5 XLM. It's part of this review."_

## Restoring archived data

Stellar archives contract data that hasn't been used for a while. When an action needs such data, its review adds a **Restore archived data** step first, with its own network fee.
