# 📤 Pay Many Addresses

**Disperse** sends one token to many addresses in a single confirmation.

**Where:** Home → **Disperse**, or the side menu.

|                  |                                                              |
| ---------------- | ------------------------------------------------------------ |
| Recipients       | 2 to 100 per dispersal                                       |
| Token            | One token per dispersal: XLM or any token you hold           |
| Alliodesk fee    | None. You pay the Stellar network fee.                       |
| Custody          | The Disperse contract never holds your funds. Each payment goes straight from you to its recipient. |

To pay a single address, use **Send** instead.

## Build your list

Pick the **Token**, then add recipients any of these ways:

* **Type them in.** Enter an address and an amount, and tap **Add**.
* **Paste list.** One recipient per line: an address, then its amount, with a comma, a tab or a space between them. An address alone works too; enter or split its amount afterwards.
* **Import.** Read recipients from a CSV or text file with one recipient per line.

Amounts are written as digits with a point for decimals, like `12.5`.

### Reviewing pasted or imported lines

Before anything is added, **Review lines** shows what each line is, with filters for **All**, **Valid**, **Duplicates** and **Invalid**.

* For a duplicate address you choose **Merge** (its amount is added to the first) or **Skip** (it's left out). **Merge all** and **Skip all** do it in one tap.
* **Share invalid lines** sends the unreadable lines back out, so you can fix them at their source.
* **Add to list** adds the lines you kept. If the import holds more recipients than a dispersal takes, the screen says how many too many.

### Tools

| Tool                 | What it does                                                                                                   |
| -------------------- | -------------------------------------------------------------------------------------------------------------- |
| **Split equally**    | Divides one total among everyone on the list. If it doesn't divide evenly, the first few get the smallest unit more, so it adds up exactly. |
| **Merge duplicates** | Turns every address listed more than once into one row, with the amounts added up.                             |
| **Export**           | Shares or saves the list as a CSV file.                                                                        |
| **Clear**            | Empties the list, after asking.                                                                                |

Swipe a row away to remove a recipient. A banner offers **Undo**.

The footer keeps a running **Total to send**, the number of **Recipients** and your **Balance after**.

## Checks before you can review

Alliodesk checks that every recipient exists and can receive the token. Anything that would make a payment fail is listed as an **issue to fix**, and **Review** stays off until the list is clean:

* A recipient **hasn't enabled** the token, so it can't receive it.
* A recipient's account **doesn't exist yet** and the token isn't XLM. Only XLM can create an account.
* A recipient's account doesn't exist yet and its XLM amount is **under 1 XLM**, the amount that creates it.
* An address is **listed more than once**. Merge it.
* A recipient is the **token's own contract or the Disperse contract**. Whatever is sent there is lost for good.
* **No contract exists** at a C… address.
* The address is a muxed address (it starts with M). Disperse takes G… and C… addresses.
* A recipient has **no amount**, or the total is **more than you can send**.

Some things are allowed, with a note so you can double-check:

* **New account**: the account doesn't exist yet, and the XLM you send creates it.
* **Contract**: the recipient is a contract, not a wallet. Most contracts can't send tokens back.
* **You**: your own address is on the list.

## Review and send

The review shows the token, the total, the number of **Recipients**, the number of **Transactions**, any **Accounts this creates** and any **Contracts, not wallets**. Tap **Read every address and amount** to see the whole list, each address in full.

You confirm once for the whole dispersal.

### Long lists

One Stellar transaction can carry only so many payments, so a long list is sent as several transactions, about 50 recipients each, one after another. Within a transaction it's all or nothing: either everyone in it is paid, or nobody is.

If one transaction fails, the ones after it aren't sent, and you see exactly who was paid.

## The result

| Result                  | Meaning                                                                                                                |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **Sent to everyone**    | Every recipient on the list was paid.                                                                                  |
| **It stopped partway**  | One transaction failed, so only some recipients were paid. The result lists them as **Paid** and **Not paid**.          |
| **Sent, not confirmed** / **Outcome unknown** | A transaction went out but its result isn't known yet. Open it with **View** and check it before you pay those recipients again. |

After a partial dispersal, **Back to the list** returns to a list that holds only the recipients who weren't paid, so sending again pays no one twice. **Export what was paid** saves a CSV of the recipients that were paid and their amounts.
