# 👤 Create Your Account

An Alliodesk account is a Stellar wallet. There are several ways to make or open one, and they differ in one thing that matters: where the wallet's key lives and how you get back in.

## The ways in

The first screen offers four buttons and a **More options** link.

| Way in                      | Where the key lives                                                                                           | Getting back in on a new iPhone                                  |
| --------------------------- | ------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| **Continue with Apple**     | A Privy wallet on Stellar, secured by your Apple sign-in. Alliodesk never holds your keys.                    | Continue with the same Apple account                             |
| **Continue with Google**    | A Privy wallet on Stellar, secured by your Google sign-in. Alliodesk never holds your keys.                   | Continue with the same Google account                            |
| **Continue with email**     | A Privy wallet on Stellar, secured by a 6-digit code sent to your email. No password.                         | Continue with the same email                                     |
| **Continue with a passkey** | Derived from your passkey each time it signs. It is never stored, on your iPhone or on a server.              | Use the same passkey. Your 24-word backup is in Profile          |
| **Import a wallet**         | In your iPhone's Keychain. Alliodesk never sees it.                                                           | Import your recovery phrase or secret key again                  |
| **Watch an address**        | No key. View only.                                                                                            | Enter the address again                                          |

## Apple or Google

Tap **Continue with Apple** or **Continue with Google** and finish the sign-in sheet. The same sign-in opens the same wallet on any device.

## Email

1. Tap **Continue with email** and enter your address.
2. Tap **Send code**. A 6-digit code arrives by email.
3. Enter the code. A new code can be sent after a short wait, and **Use a different email** takes you back.

There is no password to make or remember.

{% hint style="info" %}
If your account was made with an email **and a password** in DyorHQ, as Alliodesk was called before, it won't open here. The app tells you _"This email has an account with a password."_ and offers **Use Email and password**. You can also open it from **More options** → **Email and password**.
{% endhint %}

## Passkey

Tap **Continue with a passkey**. Alliodesk uses your Alliodesk passkey on this iPhone, or makes a new one if you have none. A passkey you made when the app was called DyorHQ still works. You confirm with Face ID or Touch ID.

* Your wallet's key comes from your passkey each time it is needed. It isn't stored anywhere.
* The same passkey gives the same wallet on any device.
* Your passkey also derives a **24-word recovery phrase**. You can show it under Profile → **Manage Wallets** → **Export Recovery Phrase**. It restores the same Stellar wallet in Alliodesk (through Import a wallet) or in another Stellar wallet, without the passkey.
* Keep your passkey in Apple's Passwords app. Some other passkey providers lack a feature Alliodesk needs, and the app tells you if yours can't be used.

If you close the passkey sheet, the app offers **Create a new account** or **Use a passkey from another device**.

## More options

### Use what you already have

* **Recovery phrase or secret key.** Opens **Import a wallet**. Enter a recovery phrase of 12, 15, 18, 21 or 24 words, or a Stellar secret key (it starts with S and has 56 characters). A **Wallet found** card shows the address it opens: check that it is the address you expect, then tap **Import**. The key is kept in your iPhone's Keychain. If Alliodesk goes to the background while you type, the field is cleared.
* **I already have a passkey.** Signs in with the passkey you made before.
* **Email and password.** Only for accounts made with an email and a password in DyorHQ, as Alliodesk was called before. Your password unlocks the account, and Alliodesk can't recover it. A password reset makes a new, empty wallet: the old wallet still needs the old password.

### Without signing in

* **Watch an address.** Enter a Stellar account address (it starts with G). You see its balances and activity. Nothing can be sent from it, and there is nothing to set up.

{% hint style="danger" %}
Never type a secret key or recovery phrase into an address field, and never share one with anyone. Alliodesk support will never ask for it. If you paste a secret key into the Watch field by mistake, the app clears the field, but the key may still be on your clipboard.
{% endhint %}

## Account setup

After you sign in, Alliodesk creates your account on the Stellar network and enables USDC for it. You sign once, and Alliodesk pays the network fee. See [Quickstart](quickstart.md).

If setup is interrupted, nothing was spent. **Try again** picks up where it stopped. If you sign out during setup, sign in again the same way to finish it.

## Returning accounts

An account that is already set up goes straight to Home when you sign in. Alliodesk decides this from the Stellar ledger, so it works on a new iPhone too.

Next: [Fund Your Wallet](fund-your-wallet.md) and [Self-Custody & Security](../platform/self-custody-and-security.md).
