# 🚪 Export, Sign Out & Delete Account

## Export your wallet

**Where:** Profile → **Manage Wallets**.

What you can export depends on how you signed in.

### Passkey accounts

**Export Recovery Phrase** shows the 24-word recovery phrase your passkey derives.

* It asks for your passkey every time and is never stored.
* The words hide after a minute unless you keep them showing.
* The phrase is a second way in: it opens the same Stellar wallet in Alliodesk through **Import a wallet**, or in another Stellar wallet such as Freighter, LOBSTR or xBull, even without your passkey.

### Imported wallets

**Export Wallet → Show Stellar secret key** reveals the key (it starts with S) after Face ID or your passcode. The key never leaves your device. Import it into any Stellar wallet to reach the same account.

Only the recovery phrase or secret key you imported brings this wallet back in Alliodesk, so keep your own copy.

### Apple, Google and email accounts

These use a Privy wallet secured by your sign-in. Manage Wallets states: _"Privy holds this wallet's key, not Alliodesk."_ The same sign-in opens the wallet on any device.

Key export isn't available for these accounts yet. The **Export Wallet** row reads _"Key export for this wallet type isn't set up in this build yet."_ To move your funds to another wallet, send them.

### Email and password accounts

An account made with an email and a password in an earlier version of the app, when it was called DyorHQ, can show its Stellar secret key under **Export Wallet**, like an imported wallet.

### Watched addresses

There is no key to export.

{% hint style="danger" %}
Anyone with your recovery phrase or secret key has full control of your funds. Never share them. Alliodesk support will never ask for them. Only enter them into Alliodesk or a wallet you trust. A hardware wallet is safest.
{% endhint %}

## Sign out

**Where:** Profile → **Sign Out** (**Forget This Device** for a passkey account, **Stop Watching** for a watched address).

| Wallet type              | What signing out does                                                                                                                             |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Apple, Google, email** | Signs you out. Your wallet stays with your account; sign in again the same way to use it.                                                         |
| **Passkey**              | **Forget This Device** removes the account from this iPhone. Your passkey keeps the account and its funds; sign in with it again anytime.          |
| **Imported**             | Removes the key from this iPhone. Only the recovery phrase or secret key you imported brings the wallet back. Export it first if you haven't saved it. |
| **Watched address**      | Stops showing that address.                                                                                                                       |

## Delete account

**Where:** Profile → **Delete Account**, at the bottom of Profile. It works for every sign-in method, and the screen lists exactly what it deletes for yours.

{% hint style="danger" %}
**Apple, Google and email accounts: deleting destroys the wallet.** Your sign-in account at Privy is deleted, including its wallet, and afterwards nobody can recover it. Key export isn't available for these accounts yet, so **send your funds to another wallet and withdraw your Earn positions before you delete**.
{% endhint %}

### What is deleted

For every account:

* Your public Stellar profile: its handle and photo, and the reports and blocks you made.
* Every key, session and cache stored on this iPhone. You're signed out.

Depending on how you signed in, also:

| Sign-in                  | Also deleted                                                                                                   |
| ------------------------ | -------------------------------------------------------------------------------------------------------------- |
| **Apple, Google, email** | Your sign-in account at Privy, including its wallet. Your Alliodesk profile data, alerts and notification history. |
| **Passkey**              | Your passkey: Alliodesk asks your passkey app to remove it. Your Alliodesk profile data, alerts and notification history. |
| **Imported**             | The imported key on this iPhone, and the balances, settings and caches kept for it.                            |

Your public profile is deleted first, then everything on the iPhone. If the profile can't be deleted, for example with no connection, **nothing is deleted** and you can try again.

### What stays

Transactions you made and coins you launched stay on the Stellar network. Nothing can remove them. Images you published for those coins stay online, because the coins point to them.

### What could be lost

Deleting your account doesn't move your funds, but it can remove your only way to reach them.

* **Apple, Google and email accounts.** The wallet is deleted with the Privy account. Anything left in it is unreachable.
* **Passkey accounts.** Deleting removes the passkey. The screen lists what could be lost: the XLM and tokens in your Stellar wallet, your Earn positions, and funds the same passkey holds on other networks. All of it stays where it is, but without the passkey or its 24-word recovery phrase nothing can move it. The screen offers to **export the recovery phrase** and to **send funds out** first.
* **Imported wallets.** The key is removed from this iPhone. Your own recovery phrase or secret key is the only way back.

### Steps

1. Read the list for your account and turn on the acknowledgement: _"I understand only my own backup can recover my funds"_. Passkey accounts export their recovery phrase first, or turn on _"I understand I may permanently lose these funds"_.
2. Type **DELETE** in the confirmation field.
3. Tap **Delete Account**. Passkey accounts tap **Delete with Face ID** instead.

If you signed in with Apple, the screen also tells you how to stop using Sign in with Apple for the app in iOS Settings, where it may be listed as Alliodesk or DyorHQ.

{% hint style="warning" %}
Deletion cannot be undone.
{% endhint %}

## Accounts from an earlier version

If your account had a wallet on the Monad network in an earlier version of the app, when it was called DyorHQ, Profile shows a **Monad wallet** row. That wallet is still yours. Alliodesk no longer shows its balances or signs for it: tap **Export Key** and import the key into a wallet app that supports Monad to move what it holds.
