# 🔐 Self-Custody & Security

Alliodesk is self-custodial. This page explains what that means in practice and the protections built into the app.

## What Alliodesk never does

* **Never holds your keys.**
  * A **passkey** account's key is derived from your passkey each time it signs. It is never stored, on your device or on a server.
  * An **imported** wallet's key is kept in your iPhone's Keychain. Alliodesk never sees it.
  * **Apple, Google and email** sign-ins use a Privy wallet on Stellar, secured by your sign-in. The key is held by Privy, not Alliodesk.
* **Never holds your funds.** Swaps go through Soroswap, Aquarius or the Stellar DEX, lending goes to Blend's pool, and launches and dispersals go through public Alliodesk contracts. The Disperse contract never holds a balance: each payment goes straight from you to its recipient.
* **Never signs for you.** Every transaction is signed on your iPhone after you confirm its review.
* **Never asks for your key.** Support will never ask for a recovery phrase, password or secret key. Anyone who does is not Alliodesk.

## What you are responsible for

* **Your way back in.** Your Apple, Google or email account; your passkey and its 24-word backup; or the recovery phrase or secret key you imported. Alliodesk can't recover any of them for you.
* **Your XLM for network fees.** Alliodesk pays only your account's setup.
* **Checking what you trade.** Anyone can issue a Stellar asset with any code, a real one's included. Check the issuer or contract of an unverified token.

## Protections built in

| Protection                         | What it does                                                                                                                                                                                                                              |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Review before signing**          | Every action opens a review that shows what it spends, receives, enables and pays in fees. Nothing is signed or sent until you confirm.                                                                                                   |
| **Your phone checks the transaction** | Alliodesk's server builds each transaction, but your phone decodes it and checks what it spends, receives and pays against the review before it signs, and refuses anything else. On testnet it doesn't check the network fee.            |
| **One approval per action**        | Confirming asks for Face ID, Touch ID or your passcode once per action; a passkey account asks for its passkey. An action made of several transactions is approved once. **Claim All** is the exception: each claim is its own action. An iPhone with no passcode can't ask, so set one.    |
| **Pinned contracts**               | The app signs calls only to the contracts built into it, listed in [Contracts & Addresses](../resources/contracts-and-addresses.md).                                                                                                      |
| **App Lock**                       | Profile → **Security** → **Require Face ID**. It also asks before you sign out, delete your account or turn App Lock off. A passkey account's passkey is its lock.                                                                        |
| **Price-impact protection**        | Swap warns from 5% price impact (the button reads **Swap anyway**), makes you hold to confirm from 10% or when the impact can't be read, and blocks a buy above 15% unless you allow it. See [Slippage & Price Impact](../spot/slippage-and-price-impact.md).                                 |
| **Token badges**                   | **Unverified** marks an asset Alliodesk doesn't list. **Not the real USDC** (and the like) marks a look-alike. **Alliodesk Launch** marks a coin made on the launchpad.                                                                         |
| **Address checks**                 | Send and Disperse check that a recipient exists and can receive the asset. A secret key pasted into an address field is refused with a warning.                                                                                           |
| **Privacy cover**                  | When the app leaves the foreground, a cover hides the screen so the app-switcher snapshot can't show a phrase, a key or a balance.                                                                                                        |
| **Secrets stay hidden**            | A secret key or recovery phrase is shown only after Face ID, your passcode or your passkey. A passkey's 24 words hide again after a minute unless you keep them showing. The import field is cleared if the app goes to the background.   |
| **Launch terms are bound**         | A launch is signed for the terms its review showed. If the launchpad's terms changed in the meantime, nothing is signed and the app asks you to review again.                                                                             |
| **Locked liquidity**               | A graduated coin's liquidity is locked in its pool forever. Nobody can withdraw it.                                                                                                                                                      |

## When something goes wrong mid-way

If a transaction was signed and handed over but no answer came back, the app says so: _"sent, outcome unknown"_. It never guesses. Open the transaction with **View** to check it on StellarExpert before you repeat anything.

See [Risk Disclosures](../resources/risk-disclosures.md) and [Contracts & Addresses](../resources/contracts-and-addresses.md).
