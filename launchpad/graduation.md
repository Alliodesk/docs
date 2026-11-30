# 🎓 Graduation

Graduation moves a coin from its bonding curve into a **Soroswap** pool whose liquidity is locked forever.

## The normal path

1. **The curve fills.** A buy brings the raised amount to the threshold. The coin's phase becomes **Graduating**, and curve trading stops.
2. **The coin graduates.** DyorHQ graduates it within a few minutes. You don't have to wait: anyone can tap **Graduate** on the coin's page and pay only the network fee.
3. **The pool opens.** The raised funds and the matching coins seed the pool at the curve's final price. The liquidity position is locked forever. The leftover supply, about 10%, is burned.
4. **It trades in Swap.** The coin's page reads _"The curve's liquidity is locked forever in a Soroswap pool. Trades now route through Swap."_

The review for **Graduate** shows **Who pays**: _You (network fee only)_.

## After graduation

* The creator tax stops. No creator tax is charged on pool trades.
* The Soroswap pool charges its 0.3% fee like any pool. What DyorHQ's locked liquidity earns is collected hourly, in both the pair asset and the coin, and split 50% DyorHQ and 50% the creator or holders. See [Creator Fees & Holder Rewards](fees-and-rewards.md).
* The price chart continues from the pool's trades.

## If graduation is delayed

Graduation can fail. The launchpad has a fixed sequence for that, and every step can be taken by anyone, so a coin never depends on DyorHQ alone. The waiting times below are the launchpad's terms on testnet today; a coin keeps the ones it was launched with, and its page shows the exact dates.

| Step                          | When                                             | What happens                                                                                                                        |
| ----------------------------- | ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| **Retry Graduation**          | Any time after a failed attempt                  | Anyone can retry and pay only the network fee. The page shows the **Reason** the last attempt failed. A failed attempt records the delay by itself, at once. |
| **Mark as Delayed**           | 1 hour after the curve filled without graduating | If no attempt was made at all, anyone can record the delay. It counts from 1 hour after the curve filled, whenever it is recorded. The phase becomes **Graduation delayed**. |
| **Graduate on the fallback venue** | 1 hour after the delay                      | If the coin's own venue keeps failing, anyone can graduate it on its fallback venue. The page shows **Fallback on**.                |
| **Open Refunds** (DyorHQ)     | 7 days after the delay                           | DyorHQ can switch the launch to refunds. The page shows **Refunds by DyorHQ from**.                                                 |
| **Open Refunds** (anyone)     | 30 days after the delay                          | Anyone can. The page shows **Refunds by anyone from**.                                                                              |

"The delay" is the moment a graduation attempt failed, or 1 hour after the curve filled if nobody tried. On testnet every coin graduates on Soroswap, and its fallback venue is Soroswap too, so the fallback step is a further retry.

## Refund mode

If graduation didn't happen in time, the curve's funds are shared out among holders.

* Every holder can give coins back for the **same fixed amount** of the pair asset per coin, whatever the order. Nobody gains by going first.
* There are **no fees** and **no deadline**.
* Each coin you give back is burned.
* The refund shares out what the curve holds. Fees already paid on trades aren't returned, so a refund can be less than you paid.

On the coin's page, the ticket becomes **Refund TICKER**. From Home or search, a coin in refund mode shows **Refund TICKER on its Launch page**.

Creator fees already earned stay claimable.

## What graduation doesn't guarantee

Most coins never fill their curve. A coin that doesn't simply stays on its curve, where it can still be bought and sold. And a graduated coin can still go to zero: locked liquidity means the pool can't be pulled, not that the price holds. See [Risk Disclosures](../resources/risk-disclosures.md).
