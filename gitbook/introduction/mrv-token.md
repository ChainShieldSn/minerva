# MRV and supply

MRV is the native coin of Minerva: gas is paid in it, miners are rewarded in it, and balances are held in it. The total supply is fixed at **1,016,141,665 MRV** and is made of three parts.

| Part | Amount | Where it is |
|---|---|---|
| Bridge reserve | 994,141,665 MRV | genesis balance of the native bridge vault `0x…0303`, recorded as protocol inventory |
| Mined issuance | 21,000,000 MRV | the block reward schedule, paid to miners over time |
| Migration reserve | 1,000,000 MRV | `MinervaMigrationReserve` at `0x…0205`, a one-way claim contract |

Nothing else is allocated. There is no team, treasury or liquidity allocation in the genesis. Every account other than the two contracts above started at zero, including the bridge relayer, which is funded from mined MRV.

## The ERC-20 on Robinhood Chain

MRV was first issued as an ERC-20 on Robinhood Chain (chain id 4663):

| | |
|---|---|
| Contract | `0xBCc08d83dEFafd003ec20dBAB1De2bf9E9E5E880` |
| Name, symbol, decimals | Minerva, MRV, 18 |
| Total supply | 994,141,665.187 MRV, no mint function, no owner |
| Explorer | [robinhoodchain.blockscout.com](https://robinhoodchain.blockscout.com/token/0xBCc08d83dEFafd003ec20dBAB1De2bf9E9E5E880) |

This is the only MRV token contract Minerva recognises. Any other contract named Minerva or MRV, on any chain, is unrelated.

## Why the reserve equals the ERC-20 supply

The chain honours the token that already exists instead of competing with it. The bridge reserve sits in the native vault contract, which pays out only against a guardian-attested deposit of ERC-20 MRV on Robinhood Chain. ERC-20 MRV that enters the Robinhood Chain vault leaves circulation there; native MRV released on Minerva enters circulation here. The sum of native MRV in circulation and ERC-20 MRV outside the Robinhood vault therefore never exceeds 994,141,665 MRV plus what has been mined.

The vault's `ledger()` shows at every block how much is still locked, how much has been released and how much is held as refund escrow. Nothing is minted in either direction.

## Mined issuance

The block reward starts at 1 MRV and halves every 10,500,000 blocks. The block winner receives the whole reward; uncle blocks earn nothing; there is no difficulty bomb.

| Era | From block | Reward per block | Cumulative issuance |
|---|---|---|---|
| 0 | 0 | 1 MRV | 10,500,000 MRV |
| 1 | 10,500,000 | 0.5 MRV | 15,750,000 MRV |
| 2 | 21,000,000 | 0.25 MRV | 18,375,000 MRV |
| 3 | 31,500,000 | 0.125 MRV | 19,687,500 MRV |
| 4 | 42,000,000 | 0.0625 MRV | 20,343,750 MRV |
| … | halving every 10,500,000 blocks | | |
| 60 | 630,000,000 | 0 | 21,000,000 MRV |

From block 630,000,000 there is no tail emission. Miners then earn only fees.

## Fees

Minerva uses EIP-1559 fee rules. The miner receives the priority fee plus **30 % of the base fee**; **70 % of the base fee is burned**. The indexer publishes the running burned total as `totals.burnedWei` at `/api/indexer/stats`.

## Migration reserve

`MinervaMigrationReserve` holds 1,000,000 MRV and pays it through a one-way claim path: the controller publishes a Merkle root over (recipient, amount) leaves with a deadline, each leaf is claimable once by its recipient, and after the deadline the remainder is swept to a named treasury. No root has been published on mainnet; the reserve is intact. The eligibility snapshot is a governance decision that will be published together with the root.

The full statement, reconciled from code and the live token, is the [supply statement](https://github.com/MinervaQuantum/minerva/blob/main/docs/05-supply-statement.md) in the programme repository.
