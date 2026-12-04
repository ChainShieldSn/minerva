# Fees, limits and timing

The same parameters apply in both directions on the mainnet.

| Parameter | Value |
|---|---|
| Fee | 30 basis points (0.30 %) of the amount, deducted before the release |
| Minimum | 1 MRV **after the fee**, so the smallest amount you can send is **1.00301 MRV** |
| Maximum per transfer | 100,000 MRV after the fee |
| Daily cap | 500,000 MRV per direction |
| Fast lane | up to 1,000 MRV per transfer, 5,000 MRV of unfinalised fast releases at a time |
| Deadline | each message carries a deadline; expiry can be recorded 900 s after it |

## What you receive

```text
received = sent − sent × 0.003
```

Sending 100 MRV delivers 99.7 MRV. Sending exactly 1 MRV is **rejected** by the contract (`AmountTooSmall`) because the net amount, 0.997 MRV, is under the minimum. The web app grosses the minimum up and refuses to submit an amount that would revert.

## Time to receive

| Direction | Amount | Typical time |
|---|---|---|
| Robinhood Chain to Minerva | up to 1,000 MRV | about 15 seconds: one Robinhood block, one relayer poll, one Minerva block |
| Robinhood Chain to Minerva | over 1,000 MRV, or fast-lane exposure used up | until Robinhood's `finalized` tag covers the deposit, about 20 minutes |
| Minerva to Robinhood Chain | up to 1,000 MRV | about 3 Minerva blocks plus one Robinhood block |
| Minerva to Robinhood Chain | over 1,000 MRV | 12 Minerva blocks |

The quote endpoint `/bridge/relayer/bridge/quote` and the web app's "Time to receive" row tell you which lane applies before you send.

## Liquidity

Robinhood Chain to Minerva is paid from the bridge reserve, which started at 994,141,665 MRV, so it is never short.

Minerva to Robinhood Chain is paid from ERC-20 MRV that liquidity providers deposited in the Robinhood vault. If the vault holds less than your net amount, the transfer cannot be released and will eventually be cancelled and refunded through the guardian path. The web app shows the vault's available inventory in the health line; check it before locking a large amount. See [Liquidity providers](liquidity-providers.md).

## Gas

* On Robinhood Chain you pay gas in ETH from the wallet you connect (MetaMask or any EVM wallet).
* On Minerva you pay gas in MRV from your Minerva account; the lock is a native transaction signed by Minerva Wallet.
* The release on the destination is paid by the relayer. You do nothing on the destination chain.
