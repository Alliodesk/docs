# ↔️ Deposit & Withdraw

You can move funds into and out of Earn from two places: the **Earn** tab's ticket, or **Transfer** on Home.

## Deposit (supply)

1. Open the **Earn** tab and pick a market from the header.
2. Keep **Deposit** selected and enter an amount. **Est. yearly interest** shows what it would earn in a year at today's rate.
3. Tap the button to open the **Supply to Earn** review. It shows the asset, the amount, the market's **Supply APY** and the network fee.
4. Confirm.

If your wallet holds less of the asset than you typed, the ticket offers **Swap for** that asset, which opens Swap.

## Withdraw

1. On the same ticket, switch to **Withdraw**.
2. Enter an amount, up to what you've supplied.
3. Review and confirm.

When you withdraw your whole position, the review shows the least that will arrive. The interest earned until the withdrawal goes through comes with it.

If your account no longer has the asset enabled, the withdrawal's review enables it as part of the same action.

## From Home: Transfer

**Home → Transfer** does the same with a direction switch:

* **Spot → Earn** moves an asset from your wallet into a market. It shows _In wallet_ for what you can move.
* **Earn → Spot** withdraws it back. It shows _Supplied_ for what you have in the market.

Tap the market row to choose among Earn's markets, each with its APY.

## When it won't go through

| Message                                                            | Why                                                                                   |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| _More than you've supplied._                                       | The withdrawal is larger than your position in this market.                           |
| _The pool doesn't have that much free to withdraw right now._      | Borrowers hold too much of the market's supply. Try a smaller amount, or wait.        |
| _Deposits are paused in this pool._                                | Blend froze the pool. Withdrawals still work.                                         |
| _Not enough XLM for the network fee._                              | Add XLM, or deposit less XLM so the fee and your minimum balance are covered.         |

## Things to know

* **Withdrawals depend on liquidity.** Your funds are lent out. If utilization is very high, a withdrawal may have to wait until borrowers repay or others deposit. **Free to withdraw** shows what the market can pay out at once.
* **Rates move.** The APY you see is today's, not a fixed rate.
* **Blend is a third-party protocol.** Alliodesk doesn't control it. See [Risk Disclosures](../resources/risk-disclosures.md).
