# Liquidity providers

Liquidity providers (LPs) deposit ERC-20 MRV into the liquidity vault on Robinhood Chain. That MRV is what users receive when they bridge native MRV from Minerva to Robinhood Chain. In return LPs receive half of every bridge fee, added to the vault once a week.

This is not wrapped MRV and not a minting bridge: your deposit is real MRV that the vault pays out to bridge users, and MRV flowing the other way (deposits into the adapter that have settled) replenishes the inventory.

## Deposit and withdraw

* Deposit at [mainnet.minervachain.org/bridge/liquidity](https://mainnet.minervachain.org/bridge/liquidity) with a Robinhood Chain wallet such as MetaMask. You receive vault shares. The Minerva Wallet's **Earn** tab shows the pool and your position read-only and opens this page for deposits.
* Withdrawals use a request-and-cooldown flow with a **7-day cooldown**. The MRV amount is fixed when you request the withdrawal, and that MRV is excluded from the liquidity available to the bridge.
* If one-sided demand has drained the vault, a withdrawal can be delayed until inventory returns from settled deposits or new LPs.

## How LPs are paid

Every bridge transfer pays a 0.3 % fee. **50 % of the fees of every completed transfer, in both directions,** go to LPs:

* Once a week, on Thursday at 00:00 UTC, the fee-share payer `0x972ff91Ec7DfdE53e3FcBF0ADC43DEAA80D8440D` adds that MRV to the vault's LP inventory with `replenish(lpAmount, 0)`.
* No new shares are created, so the value of every share rises. You collect it when you withdraw.
* Fees count from transfers started on or after 7 December 2026. Each transfer's fee is paid at most once.
* A week with no LPs in the vault, or a payer short of MRV, rolls its share into the next week.

There is no fixed rate: what LPs receive is what users pay in fees. Live figures and every payout are on the [stats page](https://mainnet.minervachain.org/bridge/stats).

The vault also has a time-weighted ETH reward distributor. It is not funded and the app does not show it.

## The ledger

The vault exposes `ledger()` with `lp`, `protocol`, `queuedWithdrawals`, `reserved` and `balance`, and the invariant `balance == lp + protocol + queuedWithdrawals` holds at every block. The Minerva vault exposes `lpInventory`, `protocolInventory`, `escrow` and `balance` with `balance == lpInventory + protocolInventory + escrow`. These identities are fuzz-tested; the full accounting is in the [bridge accounting and rewards specification](https://github.com/MinervaQuantum/minerva/blob/main/docs/03-bridge-accounting-and-rewards-spec.md).

## Risks

* **Liquidity risk.** Your principal is the bridge's inventory. While demand from Minerva to Robinhood Chain exceeds the other direction, your MRV is paid to bridge users and your withdrawal waits for inventory.
* **Fast-lane reorg risk.** A release under 1,000 MRV is paid after one block. If the source chain drops that block afterwards, the pool, not the recipient, carries the loss, bounded by the 1,000 MRV per-transfer and 5,000 MRV exposure caps.
* **Classical boundary.** The Robinhood Chain contracts are controlled by secp256k1 guardians and a classical admin. A secp256k1 break could forge releases out of the Robinhood vault. See [Security assumptions](security-assumptions.md).
