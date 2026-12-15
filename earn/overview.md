# 🏦 Earn Overview

The **Earn** tab lends your XLM or USDC on **Blend**, a lending protocol on Stellar, and pays you interest. You can withdraw whenever the pool has enough liquidity.

{% hint style="info" %}
Rates change. They move with how much of the pool is borrowed, and nothing here promises a return. On testnet, rates come from test activity, not real markets.
{% endhint %}

## The Earn screen

* **Market header**: the asset, its **Supply APY** and the pool's status. Tap it to open **Select Market**.
* **Rates**: **Supply APY** (what lenders earn), **Borrow APY** (what borrowers pay), **Total supplied**, **Free to withdraw** and **Utilization** (how much of what was lent is borrowed out).
* **Chart**: the market's supply APY over the past week or month. Alliodesk records each market's rate every 10 minutes from when it's listed, so a new market shows _No Rate History Yet_.
* **Ticket**: **Deposit** or **Withdraw**, with **Est. yearly interest** for the amount you type, at today's rate.
* **Position**: what you've **Supplied** and **Earned** in this market, with **Supply More**.
* **History**: your deposits and withdrawals in this market.
* **Assets**: across every market, your **Total supplied**, your **Average APY** and what's **Available in wallet**.

A chip on the ticket names the Blend pool the market lends through.

## Markets on testnet

| Market          | Notes                                                                                                                      |
| --------------- | -------------------------------------------------------------------------------------------------------------------------- |
| XLM             | Lend the XLM in your wallet.                                                                                               |
| Blend test USDC | Blend's testnet pool uses its own test USDC, not the USDC in your wallet. The ticket offers **Swap for Blend test USDC**.  |

## Pool status

| Status               | What it means                                                                                          |
| -------------------- | ------------------------------------------------------------------------------------------------------ |
| **Active**           | The pool takes deposits and lends as usual.                                                            |
| **Borrowing paused** | Blend paused borrowing. Deposits and withdrawals still work.                                           |
| **Deposits paused**  | Blend paused deposits and borrowing. Withdrawals still work while the pool has free liquidity.         |

## Where your Earn positions show up

* **Home → My Holdings → Earn**: each position with the amount supplied, its APY and what it has earned.
* **Portfolio**: an Earn card, with _Earned so far_.
* **Recent Activity**: _Supplied XLM_ and _Withdrew XLM_ rows, under the **Transfers** filter.

## Fees

Alliodesk charges nothing on Earn. You pay the Stellar network fee for each deposit and withdrawal.

Next: [Deposit & Withdraw](deposit-and-withdraw.md).
