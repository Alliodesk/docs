---
description: >-
  Your all-in-one crypto app on Stellar. Swap at the best price, earn on what
  you hold, launch coins and pay many addresses at once.
---

# 👋 Welcome to DyorHQ

<figure><img src=".gitbook/assets/00-home.png" alt="DyorHQ Home on Stellar testnet: balance card, the Deposit, Withdraw, Transfer and Disperse buttons, Allocation, Top Tokens and the Home, Swap, Earn and Launch tabs"><figcaption></figcaption></figure>

## What DyorHQ is

DyorHQ is a self-custodial iPhone app on Stellar. From one account you swap tokens, earn interest, launch coins and pay many addresses in one go. Your keys stay with you, and every transaction is signed on your iPhone.

{% hint style="info" %}
**DyorHQ runs on the Stellar testnet today.** Test assets have no value, and Stellar resets its testnet from time to time. Everything in these docs describes the app as it works on testnet.
{% endhint %}

One account, four products:

| Product         | What you do                                                                                                                                           | Powered by                      |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| 🔁 **Swap**     | Swap Stellar tokens. Every swap is quoted on Soroswap, Aquarius and the Stellar DEX at the same time, and goes through the venue with the best price. | Soroswap, Aquarius, Stellar DEX |
| 🌱 **Earn**     | Lend XLM or USDC on Blend and earn interest. Withdraw whenever the pool has liquidity. On testnet the USDC market uses Blend's own test USDC.          | Blend                           |
| 🔥 **Launch**   | Fair-launch a coin on a bonding curve, paired with XLM or USDC. At graduation its liquidity moves to a Soroswap pool and is locked forever.           | DyorHQ Launchpad contracts      |
| 💸 **Disperse** | Pay up to 100 addresses in one confirmation: type them in, paste a list or import a CSV file.                                                         | DyorHQ Disperse contract        |

Plus everything a wallet needs: a Home overview, a Portfolio with your volume and fees, send and receive, a public profile with your own @handle, and an in-app notification center.

## The DyorHQ edge

* **Self-custodial by design.** DyorHQ never holds your keys. A passkey account's key is derived from your passkey each time it signs, an imported wallet's key stays in your iPhone's Keychain, and Apple, Google and email sign-ins use a Privy wallet secured by your sign-in, whose key is held by Privy, not DyorHQ.
* **An account in seconds.** Sign in with Apple, Google, an email code or a passkey. DyorHQ pays for your account's setup, so you need no XLM to start.
* **Best-price routing.** Three venues are quoted on every swap, and the best one is used.
* **You sign what you see.** Every action opens a review first. Your phone checks each transaction against that review before it signs, and refuses anything else.
* **Locked liquidity.** When a launch graduates, its liquidity is locked in a pool forever. Nobody can withdraw it, DyorHQ included.

## Where to start

1. [Quickstart (Onboarding)](getting-started/quickstart.md): from sign-in to your first swap.
2. [Create Your Account](getting-started/create-your-account.md): sign in with Apple, Google, email or a passkey, import a wallet, or watch an address.
3. [Fund Your Wallet](getting-started/fund-your-wallet.md): get free test XLM, or send test assets to your address.

{% hint style="warning" %}
DyorHQ is in early access. Read the [Risk Disclosures](resources/risk-disclosures.md) before you trade, lend or launch.
{% endhint %}
