# 🚀 Launch a Coin

**Where:** Launch tab → **New Launch**.

## What you need

* **10 XLM** for the launch fee, plus the network fee, on top of your account's minimum balance.
* Your developer buy, if you make one, in the pair asset.

If your XLM falls short, the screen says by how much before you reach the review: _"Not enough XLM: you need X XLM more. The 10 XLM launch fee, the network fee and your account's minimum balance come first."_

## The form

### Image

Tap **Choose Image** and pick a picture. Square images look best. A preview card shows your coin as it will appear on the board.

### Coin

| Field           | Rules                                                                                                             |
| --------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Name**        | Up to 32 bytes.                                                                                                   |
| **Ticker**      | 2–10 letters (A–Z) or digits, without accents, spaces or symbols.                                                 |
| **Description** | Up to 500 characters.                                                                                             |

A ticker that reads like a widely traded token's (XLM, USDC, AQUA and so on) is refused: _"This ticker looks like USDC, a widely traded token this coin isn't. Choose another ticker."_

### Pairing

Choose the asset your coin is priced in: **XLM** or **USDC**. The footer shows where it graduates and the target: _"Graduates to a Soroswap pool, liquidity locked forever, once the curve raises X."_

### Links

All optional, each an https link of at most 200 characters:

* **Website**
* **X profile**: a profile on x.com or twitter.com
* **Telegram**: a link on t.me

### Developer Buy (Optional)

Buy some of your own coin in the launch itself. The developer buy pays the curve fee and your creator tax but never the early-buy tax. If it would fill the whole curve, only what the curve needs is taken.

### Advanced

| Setting                                  | What it does                                                                                                                                                              |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Creator tax**                          | 0% to 10% in 0.25% steps. Charged on curve trades only, never after graduation.                                                                                           |
| **Share fees with holders**              | On by default. The creator tax and the creator's share of the curve fee go to holders as rewards, so there are no creator fees to claim. Turn it off to keep them.         |
| **Fee recipient (optional)**             | Another account to receive the coin's creator fees. Leave it empty to receive them yourself.                                                                              |
| **Wallet exempt from the early-buy tax** | Add up to 32 addresses that pay no early-buy tax. You and the fee recipient you set here are always exempt.                                                                           |

More on these in [Creator Fees & Holder Rewards](fees-and-rewards.md).

## The review

Tap **Review**. Besides your coin and its settings, the review lists the launchpad's own terms, so you sign for exactly what you saw:

| Row                              | On testnet today |
| -------------------------------- | ---------------- |
| **Graduation venue**             | Soroswap         |
| **Launch fee**                   | 10 XLM           |
| **Graduation grace**             | 1 hour           |
| **Fallback after**               | 1 hour           |
| **Refunds by DyorHQ after**      | 7 days           |
| **Refunds by anyone after**      | 30 days          |
| **Recipient takeover notice**    | 3 days           |
| **Recipient takeover window**    | 3 days           |
| **Pool fees collected every**    | 1 hour           |

It also shows your **Creator tax**, **Fee sharing** (On or Off), the number of **Early-buy tax exemptions** and your **Developer buy**. What each waiting time means is in [Graduation](graduation.md).

Confirm, and your coin is live on the board.

{% hint style="info" %}
If the launchpad's terms changed after the screen showed them, nothing is signed and the app asks you to review the launch again.
{% endhint %}

## After launch

* Your coin's settings can't be changed, except its fee recipient.
* Your image and the transactions stay public. Deleting your DyorHQ account doesn't remove a coin you launched.
* Track it under **My Launchpad → Coins You Launched**. See [My Launchpad](my-launchpad.md).

## If you can't launch

| Message                                                                      | Meaning                                              |
| ---------------------------------------------------------------------------- | ---------------------------------------------------- |
| _New launches are paused._                                                   | DyorHQ paused new launches for now. Existing coins keep trading. |
| _New launches open soon._                                                    | The launchpad isn't live on this network yet.        |
| _This version of DyorHQ can't launch on Stellar's new launchpad yet. Update DyorHQ._ | Update the app.                              |
