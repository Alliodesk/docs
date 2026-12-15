# 📉 Slippage & Price Impact

Two numbers decide what a swap actually brings you. They are different things.

* **Price impact** is what *your own trade* does to the pool's price. A large trade in a small pool gets a worse price for every extra unit.
* **Slippage** is how far the price may move *between your quote and the moment the swap settles*, for instance because someone else traded first.

## Slippage

Slippage tolerance sets your **Minimum received**. If the swap would bring less, it fails instead of filling worse, and you pay only the network fee.

* Set it with the sliders button at the top right of Swap. The default is **1%**.
* The slippage sheet offers **0.1%**, **0.5%**, **1%** and **3%**, or a custom value.
* On Stellar, slippage is from **0.01%** to **10%**. A custom value outside that range is capped.
* Your choice is remembered for your account.

A lower tolerance protects your price but fails more often when the market moves. A higher one fills more reliably at a worse worst case.

## Price impact

Alliodesk measures a route's price impact against its own pool's spot price. Swap shows it in Details and in the review, and on the line under the cards once it warns.

| Price impact      | What the app does                                                                                                      |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Under 5%          | Shows the figure in Details and in the review.                                                                         |
| 5% or more        | Warns on the line under the cards. Details says the pool is thin: _"you get about X% less than its price for a small amount"_. The button becomes **Swap anyway**. |
| 10% or more       | You must **hold** the review's button to confirm (**Hold to Swap**).                                                   |
| A buy above 15%   | Blocked. The button reads **Price impact too high**.                                                                   |

A blocked buy tells you how to get through: _"Price impact too high. Try up to 427 USDC."_ Swap a smaller amount, or split the trade.

### What counts as a buy

A buy is a swap that pays with **XLM or USDC**. Only buys are blocked. **Selling is never blocked**, so you can always exit a position, whatever the impact.

### Allow High Price Impact Buys

Profile → **Trading Preferences** → **Allow High Price Impact Buys**. Off by default. When on, a buy that would move the price more than 15% can go through. It still asks you to hold to confirm.

Alliodesk's server applies the same block from its own quote, so the limit doesn't depend on the app alone.

### When the impact can't be read

The app shows **Price impact unknown**, never zero, and the button reads **Swap anyway**. The review warns _"We couldn't read this swap's price impact. Check what you receive before you swap."_ and you hold the button to confirm.

## Curve trades

Trades on a launch coin's bonding curve use a fixed **1%** slippage. See [Trading on the Curve](../launchpad/trading-on-the-curve.md).
