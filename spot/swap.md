# 🔄 Swap

The **Swap** tab trades one Stellar token for another. Every swap is quoted on **Soroswap**, **Aquarius** and the **Stellar DEX** at the same time, and goes through the venue that brings the most.

## Make a swap

1. Under **You Pay**, choose a token and enter an amount, or tap **25%**, **50%**, **75%** or **100%**. With XLM, 100% keeps back the network fee and your account's minimum balance.
2. Under **You Receive**, choose the token you want.
3. DyorHQ finds the best price. Under the amount you receive you'll see:
   * **via Soroswap** (or Aquarius, or Stellar DEX): the venue the swap goes through.
   * **Price impact**: how much the swap moves the pool's price.
   * **Minimum received** at your slippage.
4. Tap **Review Swap**.
5. Check the review, then tap **Swap** and confirm.

The quote refreshes every 15 seconds while it's on screen.

## The review

| Row                  | What it shows                                                                  |
| -------------------- | ------------------------------------------------------------------------------ |
| **You pay**          | The amount and token you sell                                                  |
| **You receive**      | The quoted amount you buy                                                      |
| **Minimum received** | The least you accept, from your slippage. Below this, the swap fails instead.  |
| **Venue**            | Soroswap, Aquarius or Stellar DEX                                              |
| **Route**            | The tokens the swap passes through                                             |
| **Slippage**         | Your tolerance                                                                 |
| **Price impact**     | How much the swap moves the pool's price, or **Unknown**                       |
| **Value**            | The dollar value going in and coming out, and the difference                   |
| **Network fee**      | About what the Stellar network will charge, in XLM                             |

If the token you buy isn't enabled for your account yet, the same review enables it: _"Enabling USDC holds 0.5 XLM. It's part of this review."_

Your phone checks the transaction against this review before it signs, and refuses anything else.

## Price-impact protection

DyorHQ measures each route's price impact against its own pool's price and steps in as it grows:

| Price impact                 | What happens                                                                                              |
| ---------------------------- | --------------------------------------------------------------------------------------------------------- |
| From 3%                      | The price impact figure is highlighted.                                                                   |
| 5% or more                   | _"This pool is thin"_, and the button reads **Swap Anyway**.                                              |
| 10% or more                  | The review asks _"This swap moves the price X%. Swap anyway?"_ and you must **hold** the button to confirm. |
| A buy above 15%              | Blocked: **Price Impact Too High**. The app suggests an amount that keeps the impact under 5%.            |
| Couldn't be read             | **Price impact unknown**. It is never shown as zero, and the review asks before sending.                  |

Selling is never blocked. More in [Slippage & Price Impact](slippage-and-price-impact.md).

## Coins still on a bonding curve

A DyorHQ launch coin can't be swapped until it graduates. Swap shows _"This coin trades on its Launch page until it graduates"_ with **Open the Launch Page**. After graduation it trades here like any other token, through its Soroswap pool.

## Swap History

**Swap History** lists your swaps for a range you choose, each as sold → bought, for example _10 XLM → 1.2 USDC_.

## On testnet

Testnet pool prices are illustrative: testnet pools aren't priced like mainnet markets. Dollar values use mainnet prices.

## Fees

You pay the venue's own pool fee, which is included in the quote, and the Stellar network fee in XLM. DyorHQ adds no swap fee.
