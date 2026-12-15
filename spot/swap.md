# 🔄 Swap

The **Swap** tab trades one Stellar token for another. Every swap is quoted on **Soroswap**, **Aquarius** and the **Stellar DEX** at the same time, and Alliodesk shows the route that brings you the most. There is no venue to pick.

{% hint style="info" %}
Alliodesk runs on Stellar testnet. Swaps use testnet tokens and testnet pools.
{% endhint %}

## Make a swap

1. On the **You sell** card, enter an amount, or tap **25%**, **50%** or **Max**. The card shows how much you have **available**. With XLM, Max keeps back the network fee and your account's minimum balance.
2. On the **You receive** card, the quoted amount appears as you type, with its dollar value.
3. Tap a card's token pill to choose a different token. The arrow button between the cards flips the two sides.
4. Check the line under the cards, then tap **Review swap**.
5. Check the review, then tap **Confirm swap**.

The quick sizes show while the amount is empty. Once you type, the same spot holds the button. If the amount is more than you can swap, it reads **Insufficient XLM** (or the token you sell).

Quotes refresh every 15 seconds while Swap is on screen.

## The line under the cards

One line under the cards says the one thing to know before you review:

| Line                                    | What it means                                                                 |
| --------------------------------------- | ----------------------------------------------------------------------------- |
| **Fetching quote…**                     | The venues are being asked for a price.                                       |
| **0.05 XLM ($0.0125) network fee**      | About what the Stellar network will charge.                                   |
| **Enabling USDC holds 0.5 XLM**         | Your account hasn't enabled the token you buy. The same review enables it.   |
| **Price impact 6.2%**                   | The swap moves the pool's price a lot. See [Price-impact protection](#price-impact-protection). |
| **Price impact too high. Try up to …**  | A buy is blocked. The line names an amount that would go through, or says _Try a smaller amount._ when it can't. |

Tap **See details** at the end of the line to open Details.

## Details

**Details** shows, for the quote on screen:

| Row                  | What it shows                                                                   |
| -------------------- | ------------------------------------------------------------------------------- |
| **Network fee**      | About what the network will charge, in XLM and dollars                          |
| **Rate**             | What 1 unit of one token brings of the other. Tap it to turn the rate around.   |
| **Minimum received** | The least you accept, at your slippage. Below this, the swap fails instead.     |
| **Price impact**     | How much the swap moves the pool's price, or **Unknown**                        |
| **Route**            | The venue, or how many providers quoted. Tap it to open Route.                  |

Under the rows: _"Best route by rate and fees. Quotes refresh every 15 seconds."_ Details also explains a price-impact warning, a token the review enables, and that testnet pool prices are illustrative.

## Route

**Route** shows how the swap goes:

* **One path**, or **Split across N paths** when the amount is divided.
* Each path's share of the amount (for example **60%**), the venues it goes through, and how many pools (**1 pool**, **2 pools**). Tap a path to see the tokens it passes through.
* **Providers**: the venues that quoted this swap.

## The review

**Review swap** names the network (Stellar, with the Testnet badge) and shows **You are swapping**: what leaves your account and what arrives, with dollar values.

| Row                  | What it shows                                                                 |
| -------------------- | ----------------------------------------------------------------------------- |
| **Wallet**           | The account the swap is made from                                             |
| **Rate**             | The quoted rate. Tap it to turn it around.                                    |
| **Minimum received** | The least you accept, from your slippage                                      |
| **Price impact**     | How much the swap moves the pool's price, or **Unknown**                      |
| **Network fee**      | An estimate of what the network will charge, in XLM                           |

Tap **Transaction details** to see the **Venue**, **Route**, **Slippage**, **Value** (the dollar value going in and coming out, and the difference), and an **Enable** row when the swap enables the token you buy: _"Stellar holds 0.5 XLM of your balance while USDC is enabled. It's returned if you remove it."_

Then tap **Confirm swap**, or **Cancel**. Nothing is signed before you confirm. If your account asks for Face ID, your passcode or your passkey, it asks then. Your phone checks what each transaction spends, receives and pays against this review before it signs, and refuses anything else.

If your XLM can't cover the swap, the review says **Not enough XLM for the network fee.** with **Add XLM**.

### Hold to Swap

For a swap that moves the price 10% or more, or whose price impact couldn't be read, the button reads **Hold to Swap**. Keep your finger on it until it fills.

## In progress and complete

After you confirm, **Swap in progress** shows the pair (for example _1,000 XLM to USDC_) and each step as it's sent. _"Your swap should complete in less than a minute."_ Close stays off until the swap finishes.

**Swap complete** shows what you got, for example _1,000 XLM was swapped for 149.99 USDC_. Tap **View transaction** to open it on StellarExpert, or **Done**.

If the swap fails before anything was sent, **Swap failed** offers **Try again**, which takes you back to the review. If part of it was already sent, check that with **View** before you try again.

## Price-impact protection

Alliodesk measures each route's price impact against its own pool's price and steps in as it grows:

| Price impact      | What happens                                                                                                            |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------- |
| 5% or more        | The line under the cards shows the figure with a warning, Details says the pool is thin, and the button reads **Swap anyway**. |
| 10% or more       | You must hold the review's button to confirm (**Hold to Swap**).                                                        |
| A buy above 15%   | Blocked: the button reads **Price impact too high**, and the line suggests an amount that keeps the impact under 5% when it can (_Try up to …_), or says _Try a smaller amount._ |
| Couldn't be read  | **Price impact unknown**. It is never shown as zero. The review warns you and you hold to confirm.                      |

Selling is never blocked. More in [Slippage & Price Impact](slippage-and-price-impact.md).

## Slippage

Tap the sliders button at the top right to set your slippage. See [Slippage & Price Impact](slippage-and-price-impact.md).

## Coins still on a bonding curve

An Alliodesk launch coin can't be swapped until it graduates. Swap shows _"This coin trades on its Launch page until it graduates."_ with **Open the Launch page**. After graduation it trades here like any other token.

## Swap History

When you're signed in, tap the clock at the top left to open **Swap History**. Choose **24H**, **7D**, **30D** or **All**. Each settled swap shows as sold → bought, for example _10 XLM → 1.89 USDC_, with how long ago. Tap one to open it on StellarExpert.

## On testnet

Testnet pool prices are illustrative: testnet pools aren't priced like mainnet markets. Dollar values use mainnet prices.

## Fees

You pay the venue's own pool fee, which is included in the quote, and the Stellar network fee in XLM. Alliodesk adds no swap fee.
