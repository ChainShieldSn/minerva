# Liquidity providers

Liquidity providers (LPs) deposit ERC-20 MRV into the liquidity vault on Robinhood Chain. That MRV is what users receive when they bridge native MRV from Minerva to Robinhood Chain. In return LPs earn ETH rewards, distributed per epoch in proportion to time-weighted liquidity.

This is not wrapped MRV and not a minting bridge: your deposit is real MRV that the vault pays out to bridge users, and MRV flowing the other way (deposits into the adapter that have settled) replenishes the inventory.

## Deposit and withdraw

* Deposit through the **Liquidity** tab at `mainnet.minervachain.org/bridge`. You receive vault shares.
* Withdrawals use a request-and-cooldown flow with a **7-day cooldown**. Shares pending withdrawal stop earning rewards, and their MRV is excluded from the liquidity available to the bridge.
* If one-sided demand has drained the vault, a withdrawal can be delayed until inventory returns from settled deposits or new LPs.

## Rewards

ETH rewards are funded per epoch (7 days) and split by share-seconds:

```text
your reward = epoch ETH × your share-seconds / all share-seconds
```

Shares earn from the moment they are active (deposit, or a cancelled withdrawal) until they stop (withdrawal request). Funding that arrives during an epoch is weighted over the whole epoch, so depositing just before a top-up earns only the seconds after the deposit. An epoch with no eligible liquidity rolls its funding into the next epoch. Claiming costs gas proportional to the number of epochs since your last interaction, never to the number of depositors.

The interface shows three numbers separately: funded ETH for the epoch, your estimated allocation (which changes until the epoch ends), and claimable ETH. ETH that comes from a treasury or incentive budget is labelled as an incentive, not as bridge revenue.

## The ledger

The vault exposes `ledger()` with `lp`, `protocol`, `queuedWithdrawals`, `reserved` and `balance`, and the invariant `balance == lp + protocol + queuedWithdrawals` holds at every block. The Minerva vault exposes `lpInventory`, `protocolInventory`, `escrow` and `balance` with `balance == lpInventory + protocolInventory + escrow`. These identities are fuzz-tested; the full accounting is in the [bridge accounting and rewards specification](https://github.com/MinervaQuantum/minerva/blob/main/docs/03-bridge-accounting-and-rewards-spec.md).

## Risks

* **Liquidity risk.** Your principal is the bridge's inventory. While demand from Minerva to Robinhood Chain exceeds the other direction, your MRV is paid to bridge users and your withdrawal waits for inventory.
* **Fast-lane reorg risk.** A release under 1,000 MRV is paid after one block. If the source chain drops that block afterwards, the pool, not the recipient, carries the loss, bounded by the 1,000 MRV per-transfer and 5,000 MRV exposure caps.
* **Classical boundary.** The Robinhood Chain contracts are controlled by secp256k1 guardians and a classical admin. A secp256k1 break could forge releases out of the Robinhood vault. See [Security assumptions](security-assumptions.md).
