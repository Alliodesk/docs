# 📨 Send, Receive & Transfer

## Receive

**Where:** Home → **Deposit**, or Profile → **Receive**.

The sheet shows your Stellar address as a QR code and in full, with **Copy** and **Share**.

* Send XLM or any Stellar asset you've enabled to this address.
* **No memo is needed**: this address is yours alone.
* On testnet, the sheet also has **Fund with Friendbot**: 10,000 free test XLM, once per address.

### Enable an asset first

A Stellar account holds an asset only once it's enabled. USDC is enabled during setup; if your account doesn't have it, the sheet offers **Enable USDC to receive it**. The review shows the asset's code and its **Issuer**, so you can check you're enabling the right one. Other assets are enabled when you buy them in Swap.

Stellar holds 0.5 XLM of your balance while an asset is enabled. It's returned if you remove it.

## Send

**Where:** Home → **Withdraw**, or Profile → **Send**.

1. **Choose the asset.** Assets Alliodesk doesn't list are marked Unverified, and look-alikes are flagged. Check the issuer before you send.
2. **Enter the recipient** under **To**: a Stellar account (G…) or contract (C…) address.
3. **Enter the amount.** For XLM the sheet shows what you can send and what is locked as your minimum balance.
4. **Add a memo** if the recipient asked for one.
5. Tap **Review**, check it, and confirm.

### What the app checks about the recipient

| Message                                                                       | Meaning                                                                                              |
| ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| _That isn't a Stellar address._                                               | It isn't a G… or C… address.                                                                         |
| _That's a secret key, not an address._                                        | You pasted a key that starts with S. Never paste it anywhere, and never share it.                    |
| _This account doesn't exist yet. Sending at least 1 XLM creates it._          | A new account is created by its first XLM payment of at least 1 XLM. Other assets can't create one.  |
| _No contract exists at this address, so nothing sent there could come back._  | The C… address has no contract.                                                                      |
| _Couldn't check whether this address can receive it. Check it before sending._ | The check couldn't be made. Check the address yourself before sending.                               |

The recipient must have enabled the asset you send, unless it's XLM.

### Memos

Exchanges often share one deposit address among all their customers and need a memo to credit you. **Use the memo they give you.**

| What you type                  | Sent as                         |
| ------------------------------ | ------------------------------- |
| A number                       | A memo ID, the kind most exchanges ask for |
| Text, up to 28 bytes           | A text memo                     |
| 32 bytes in hex or base64      | A hash memo                     |

A memo goes only with XLM or another Stellar asset sent to a G… address. It can't go with a send to a contract, or with a launch coin.

{% hint style="warning" %}
A send can't be reversed. Check the address, the asset and the memo in the review before you confirm.
{% endhint %}

### Paying many people

To pay several addresses at once, use [Disperse](../disperse/pay-many-addresses.md).

## Transfer

**Where:** Home → **Transfer**.

Transfer moves an asset between your wallet and Earn:

* **Spot → Earn** supplies it to a Blend market.
* **Earn → Spot** withdraws it.

See [Deposit & Withdraw](../earn/deposit-and-withdraw.md).
