# 🎢 Trading on the Curve

Tap any coin on the Launch tab to open its page. While the coin is **on its curve**, you buy and sell it here, not in Swap.

Swap can't route a coin that's still on its curve. When you open one from Home, search or Swap, the app points you to its Launch page with a button such as **Trade TICKER on its Launch page**.

## The coin page

* **Header**: image, name, phase, price in the pair asset and in dollars, **Market cap**, and a **Graduation** gauge.
* **Price chart**: drawn from the coin's curve trades, and from its pool's after graduation.
* **Buy / Sell** ticket.
* **Your Holdings** (if you hold any): your **Balance** and its **Value**, and under **Holder rewards** your **Pending rewards** with **Claim Rewards**.
* **Creator Fees**: the creator tax, the **Curve fee share**, the fee recipient, and the claim buttons for whoever receives them.
* **Recent Trades**.
* **About**: description and links, what the coin is **Priced in**, its **Total supply**, and **View on StellarExpert**.

A holder count shown as a minimum, such as **5+**, means some of the coin's transfers haven't been read yet, so there may be more holders.

## Buy

1. Keep **Buy** selected and enter an amount of the pair asset.
2. Check the quote: the coins you receive and the fees taken.
3. Open the review, check it, and confirm.

If you hold less of the pair asset than the buy needs, the ticket offers **Get XLM** or **Get USDC**, which opens Swap.

A buy that is more than the curve still needs takes only what the curve needs. The rest stays in your wallet.

## Sell

1. Switch the ticket to **Sell** and enter a number of coins.
2. Check the quote: what you receive in the pair asset, after the curve fee and any creator tax.
3. Review and confirm.

There is no early-buy tax on sells.

## Fees on the curve

| Fee                  | Buy                                                        | Sell           |
| -------------------- | ---------------------------------------------------------- | -------------- |
| Curve fee 1%         | Yes                                                        | Yes            |
| Creator tax (0–10%)  | Yes, if the creator set one                                | Yes            |
| Early-buy tax        | First 20 seconds after launch (see below)                  | None           |

### The early-buy tax

It exists to make sniping a launch pointless. It steps down every 5 seconds:

| Time since launch | Early-buy tax |
| ----------------- | ------------- |
| 0–5 seconds       | 98%           |
| 5–10 seconds      | 25%           |
| 10–15 seconds     | 3%            |
| 15–20 seconds     | 0.3%          |
| After 20 seconds  | None          |

The fees on a buy never add up to more than 99%: the early-buy tax gives way first.

The creator, the fee recipient set at launch and any wallet the creator exempted at launch never pay it.

{% hint style="danger" %}
Buying in the first seconds without an exemption means losing almost all of what you put in to the tax. Wait for it to pass.
{% endhint %}

### Where the fees go

Half of the curve fee and early-buy tax goes to Alliodesk. The other half, plus the creator tax, goes to the creator (or the fee recipient they set), or to holders as rewards when fee sharing is on. See [Creator Fees & Holder Rewards](fees-and-rewards.md).

## How the price moves

The curve is a constant-product curve with a virtual reserve: each buy raises the price, each sell lowers it. About 68.4% of the supply is sold on the curve. At graduation about 21.6% of supply seeds the pool at the curve's final price, so there's no jump, and the rest is burned.

## Slippage

Curve trades use a fixed **1%** slippage: the trade fails if you would receive less than 99% of the quote.

## When you can't trade on the curve

* **Graduating** or **Graduation delayed**: the curve is full, so nothing trades until the coin graduates. Its page shows the graduation section instead of the ticket. See [Graduation](graduation.md).
* **Refund mode**: the ticket becomes a **Refund** ticket at one fixed rate per coin.
* **Retired launchpad**: the coin can be sold on its curve, not bought.
* **Graduated**: the page offers **Swap TICKER on Soroswap**, which opens Swap.
