# 📜 Contracts & Addresses

Everything Alliodesk touches on the **Stellar testnet**. Always confirm an address here or on [StellarExpert](https://stellar.expert/explorer/testnet) before interacting with it outside the app.

{% hint style="info" %}
These are testnet addresses. Stellar resets its testnet from time to time, and contracts are redeployed afterwards, so the addresses change. This page is updated with each new contract release.
{% endhint %}

## Alliodesk contracts

| Contract                         | Address                                                    | What it does                                                                 |
| -------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Launchpad                        | `CAEEBNR6DDXCRCHBDUGPG5AWND5L2PHHEK4A77PDPHR4MTS5XVFRTMPS` | Launches coins, runs their bonding curves, books fees, graduates and refunds. |
| LP Locker                        | `CDIZ4NTKKCEETUL6RUPHCI35IRHAB7RKB5EOZFGHN7ZFPBXPCNCCWDMP` | Holds graduated coins' liquidity, locked forever, and collects its pool fees. |
| Graduation executor (Soroswap)   | `CA7RDHGNXATQNQSIPA5P7U36NY33OPMLWICI4FFWXPYXZIWTAEBHV5BF` | Seeds a graduating coin's Soroswap pool.                                     |
| Disperse                         | `CCCAZGM7QF64LMQFDMRQRVWFIYE4HALQONMS7MX72SA6CNS4YPSCWSXG` | Pays many recipients in one call. It has no admin, no fee and no storage, and never holds a balance. |
| Retired launchpad                | `CDZD53SNMXM4H7GUHHCCMCCS3W3VRNSG63NXB4OPVK7OELYYIGKC5I6I` | The app's first Stellar launchpad. Sells and claims only.                    |

Each launched coin is its own token contract. Its address is on its page, with **View on StellarExpert**.

## Venues and protocols

|                          | Address                                                    |
| ------------------------ | ---------------------------------------------------------- |
| Soroswap Router          | `CCJUD55AG6W5HAI5LRVNKAE5WDP5XGZBUDS5WNTIVDU7O264UZZE7BRD` |
| Aquarius Router          | `CBCFTQSPDBAIZ6R6PJQKSQWKNKWH2QIV3I4J72SHWBIK3ADRRAM5A6GD` |
| Blend pool (TestnetV2)   | `CCEBVDYM32YNYCVNRXQKDFFPISJJCV557CDZEIRBEE4NCV4KHPQ44HGF` |

The Stellar DEX is part of the Stellar network itself and has no contract address.

## Assets

| Asset            | Contract                                                   | Notes                                                                       |
| ---------------- | ---------------------------------------------------------- | --------------------------------------------------------------------------- |
| XLM              | `CDLZFC3SYJYDZT7K67VZ75HPJVIEUVNIXF47ZG2FB2RMQQVU2HHGCYSC` | Stellar's native asset                                                      |
| USDC             | `CBIELTK6YBZJU5UP2WWQEUCYKLPU6AUNZ2BQ4WWFEIE3USCIHMXQDAMA` | Circle's test USDC. Issuer `GBBD47IF6LWK7P7MDEVSCWR7DPUWV3NY3DTQEVFL4NAT4AQH3ZLLFLA5` |
| Blend test USDC  | `CAQCFVLOBK5GIULPNZRGATJJMIZL5BSP7X5YJVMGCPTUEPFM4AVSRCJU` | Used only by Blend's testnet pool. Not Circle's USDC.                       |

## What the app will sign

The app signs calls only to the contracts above and to the tokens involved in your action, and only the calls each action needs:

| Action                     | What is signed                                                                                         |
| -------------------------- | ------------------------------------------------------------------------------------------------------ |
| Send                       | A payment, or the token's own `transfer` from you to the address you typed                             |
| Swap                       | The venue's swap, plus enabling the asset you buy if needed                                            |
| Earn                       | Blend's pool, to deposit or withdraw only                                                              |
| Launch and curve trades    | The Launchpad's own calls                                                                              |
| Disperse                   | The Disperse contract, which transfers straight from you to each recipient                             |
| Enable an asset            | A trustline for the asset whose issuer the review shows                                                |

The app never signs a token `approve`, so no contract is left with an allowance over your tokens.

## Explorer

Every transaction, address and contract in the app has a **View on StellarExpert** link. Your full history is under Profile → Recent Activity → **Open full history on StellarExpert**.
