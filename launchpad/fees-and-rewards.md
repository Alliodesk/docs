# 💸 Creator Fees & Holder Rewards

Every launch earns fees from trading. At launch, the creator decides who gets the creator's side of them: the creator, or the coin's holders.

## What is collected

| When                 | Fee                                                                 | Split                                                                                |
| -------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| **On the curve**     | 1% curve fee, plus the early-buy tax in the first 20 seconds        | 50% Alliodesk, 50% creator or holders                                                |
| **On the curve**     | Creator tax, 0% to 10%, set at launch                               | 100% creator or holders                                                              |
| **After graduation** | The 0.3% Soroswap pool fee earned by Alliodesk's locked liquidity    | 50% Alliodesk, 50% creator or holders, in both the pair asset and the coin           |

After graduation there is no creator tax. Pool fees are collected hourly. A collection takes only the fees the locked position has earned, at most 0.5% of the position per round. The liquidity itself stays locked.

Alliodesk keeps the coins it collects from pool fees. It earns no holder rewards on them, and they aren't sold automatically.

## Fee sharing: creator or holders

The **Share fees with holders** setting is chosen at launch and is **on by default**.

| Fee sharing | Who receives the creator's side                                                                                                       |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **On**      | The coin's holders, as rewards. There are no creator fees to claim.                                                                   |
| **Off**     | The creator, or the fee recipient the creator set. Fees wait in the launchpad until they're claimed.                                  |

The coin's page shows which applies under **Creator Fees**.

## Holder rewards

With fee sharing on, rewards build up for everyone who holds the coin.

* On the curve they're paid in the pair asset. After graduation, holders also earn part of the pool fees, in the coin and in the pair asset.
* Claim them with **Claim Rewards** under **Your Holdings** on the coin's page, or from [My Launchpad](my-launchpad.md).
* Rewards just paid in are claimable from the next ledger, a few seconds later.
* A coin's DEX pools are excluded from holder rewards once Alliodesk verifies them. Other contracts that hold the coin, such as lending markets and vaults, keep earning rewards that only they can claim.

## Creator fees

With fee sharing off, the creator earns the creator tax plus half of the curve fee and of any early-buy tax on every curve trade, and after graduation half of what the locked liquidity earns.

* Claim them with **Claim Creator Fees** on the coin's page, or from My Launchpad.
* The page shows the **Curve fee share**: the part of every curve trade's fee that goes to the creator, as a percent of the trade.

## The fee recipient

The account that receives a coin's creator fees is its **fee recipient**. It's the creator unless the creator set another at launch.

### Changing it yourself

The current recipient can hand the fees to another account with **Change Fee Recipient**.

* _Curve fees earned so far stay with the current recipient. Pool fees not yet collected go to the new one._
* The review shows **Pool fees not collected yet**. You can wait for the hourly collections to take them, or change now.
* Fees earned before a change show as **Owed to you** and are collected with **Claim Owed Fees**.

### A change proposed by Alliodesk

Alliodesk's admin can propose a new recipient for a coin. The current recipient is protected:

1. The page shows the **Proposed recipient** and when the change **Takes effect**: after a **3-day** notice.
2. The current recipient can tap **Veto** at any time while the proposal is pending, which cancels it.
3. If it isn't vetoed, the change can be applied with **Apply Change** during the **3 days** after the notice. After that it lapses.

## Claims cost a network fee

Each claim is its own transaction with its own network fee. If creator fees no longer go to you, the claim is refused: _"These creator fees now go to the coin's fee recipient, not to you."_
