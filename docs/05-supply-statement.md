# Minerva supply statement

Status: reconciled from code and from the live MRV token (2026-12-03). Numbers marked *code* are
what the node and contracts in this repository enforce today; numbers marked *token* are read from
the MRV ERC-20 on Robinhood Chain; numbers marked *decision* are genesis allocations fixed on
2026-12-03 that the mainnet genesis must implement.

**Total supply: 1,016,141,665 MRV.** It has three parts: a bridge reserve of 994,141,665 MRV that
backs the MRV already in circulation on Robinhood Chain one for one, 21,000,000 MRV of mined
issuance, and a 1,000,000 MRV migration reserve. The 26,500,000 MRV cap in the original whitepaper
is superseded by this statement (section 2).

## 1. Mined issuance (code)

Source: `blockReward` schedule in every Minerva genesis (`network/clients/minerva-node/config/*/genesis.json`),
paid by `minervaBlockReward` to the block winner only (no uncle rewards, no difficulty bomb,
`disposalBlock: 0`). Tests: the reward schedule test across halving boundaries in
`params/mutations`.

| Era | From block | Reward per block | Era issuance | Cumulative |
|---|---|---|---|---|
| 0 | 0 | 1 MRV | 10,500,000 MRV | 10,500,000 MRV |
| 1 | 10,500,000 | 0.5 MRV | 5,250,000 MRV | 15,750,000 MRV |
| 2 | 21,000,000 | 0.25 MRV | 2,625,000 MRV | 18,375,000 MRV |
| 3 | 31,500,000 | 0.125 MRV | 1,312,500 MRV | 19,687,500 MRV |
| 4 | 42,000,000 | 0.0625 MRV | 656,250 MRV | 20,343,750 MRV |
| 5 | 52,500,000 | 0.03125 MRV | 328,125 MRV | 20,671,875 MRV |
| ... | halving every 10,500,000 blocks | | | |
| 60 | 630,000,000 | 0 | 0 | 21,000,000 MRV |

- Total scheduled issuance: **21,000,000 MRV** (sum of the schedule, 61 entries, zero from the 61st).
- No tail emission: from block 630,000,000 the only miner revenue is transaction fees.
- Base fee split (decision D8, implemented): from the emission activation the block producer
  receives the priority fee plus **30 % of the base fee**; **70 % of the base fee is burned**
  (`MinervaBaseFeeMinerShare`, verified by `TestMinervaBaseFeeSplit` and live by
  `pnpm devnet:migration-smoke`, which reconciles a block's coinbase delta).

## 2. The MRV token on Robinhood Chain (token)

MRV exists today as an ERC-20 on Robinhood Chain (chain id 4663):

| Field | Value |
|---|---|
| Contract | `0xBCc08d83dEFafd003ec20dBAB1De2bf9E9E5E880` |
| Name, symbol, decimals | Minerva, MRV, 18 |
| Total supply | 994,141,665.187 MRV (read on 2026-12-03; no mint function is exposed and the contract has no owner) |
| Explorer | https://robinhoodchain.blockscout.com/token/0xBCc08d83dEFafd003ec20dBAB1De2bf9E9E5E880 |
| Market | https://dexscreener.com/robinhood/0xf967a79f47a9a82d31f137d201319e997e8237ac39539d977b1657e8c1ce7b7c |

This is the only MRV token contract Minerva recognises. Any other contract named Minerva or MRV on
any chain is unrelated. The website publishes the same address at
https://minervachain.org/token/.

The ERC-20 becomes the native coin of the Minerva chain through the bridge (`bridge/`): a holder
deposits ERC-20 MRV into the Robinhood Chain deposit adapter and, after finality and a guardian
threshold, receives native MRV from the `MinervaNativeBridgeVault` on Minerva. Native MRV bridged
the other way is released from the Robinhood Chain liquidity vault. Neither direction mints: both
sides pay out of inventory they already hold, which is why the native side needs a reserve equal
to the ERC-20 supply.

## 3. Genesis allocations (decision of 2026-12-03)

| Allocation | Amount | Status | Where |
|---|---|---|---|
| Bridge reserve | 994,141,665 MRV | decision | genesis balance of `MinervaNativeBridgeVault` on mainnet as protocol inventory; released only against ERC-20 MRV escrowed on Robinhood Chain, so it enters circulation one for one as the ERC-20 leaves it |
| Mining | 21,000,000 MRV | code | the `blockReward` schedule in section 1 |
| Migration reserve (one-way claim programme) | 1,000,000 MRV | code (contract) + decision (amount) | `MinervaMigrationReserve` at `0x...0205` in every Minerva genesis; funded on `minerva-devnet` (exercise only) and on mainnet; 0 on the testnet |
| **Total** | **1,016,141,665 MRV** | decision | the sum of the three lines; nothing else is allocated |

Why the reserve equals the ERC-20 supply: MRV was issued as an ERC-20 before the chain had a
mainnet. The chain honours that issuance instead of competing with it. The reserve is not a team
balance: it sits in the vault contract, which pays out only on a guardian-attested deposit from
the other chain, and the vault's `ledger()` shows at every block how much is still locked, how
much has been released and how much is held as refund escrow. Circulating native MRV plus ERC-20
MRV outside the Robinhood Chain vault therefore never exceeds 994,141,665 MRV plus what has been
mined.

Superseded figures. The whitepaper's 26,500,000 MRV cap, with a 3,000,000 MRV vested treasury and
1,500,000 MRV for liquidity and audits, was written before the token launched. Those two lines
are dropped: no treasury or liquidity allocation exists, and none will appear in the mainnet
genesis. The migration reserve and the mining schedule are unchanged.

Development profiles prefund accounts that are **not** allocations:

| Profile (chain id) | Prefund | Purpose |
|---|---|---|
| `minerva-devnet` (77137) | 1,000,000 MRV to the devnet PQ account | local development and smokes |
| `minerva-testnet` (77138) | treasury account funded at the 2026-10-23 relaunch; the faucet, the testnet bridge vault (1,000 MRV) and testnet contract deployments are paid from it and from mined MRV | public testnet; test MRV has no value |

The Minerva mainnet (chain 77139) launched on 2026-12-04 from
`network/clients/minerva-node/config/minerva-mainnet/genesis.json`, genesis hash
`0xc6c1ed201cf79b13116217843a4711628f02d58bedfa4100a7fb3b4385f7dd07` (final). It implements the table
above and nothing else: the bridge reserve is the vault's genesis balance (recorded as protocol
inventory in its ledger) and the migration reserve is the balance of the claim contract; every other
account, including the relayer, started at zero. Block rewards go to the miner account
`0x8d9995f821f7EcA7FcE62bb81Ce20B84e4Ac5792`.

## 4. Migration reserve and claims to date

`MinervaMigrationReserve` (`network/contracts/src/MinervaMigrationReserve.sol`, system address
`0x...0205`) holds the allocation and pays it through a one-way claim path: the controller (a
PQ-controlled account written into storage slot 0 at genesis) publishes one Merkle root over
(recipient, amount) leaves with a claim deadline; each leaf is claimable once and only to its
recipient; after the deadline the controller sweeps the remainder to a named treasury; nothing
claimed can come back as a claim. `ledger()` returns reserve, allocated, claimed, outstanding and
swept. Evidence: 6 Foundry tests and `pnpm devnet:migration-smoke` (root set once, claim once,
re-claims and bad proofs refused, ledger reconciles).

Claims to date on a public network: **0**. The testnet reserve holds 0 MRV and the mainnet reserve
holds its full 1,000,000 MRV; no root has been published. The eligibility snapshot that produces the root is a governance decision and must be
published with the root.

## 5. Burned base fees to date

The public testnet (chain 77138, relaunched 2026-10-23) burns 70 % of every block's base fee.
The reconciliation is `sum(baseFeePerGas * gasUsed * 0.7)` over all blocks. The testnet indexer
publishes the running total as `totals.burnedWei` at
`https://testnet.minervachain.org/api/indexer/stats` (per day under `/stats/daily`), and the
explorer at `https://testnet.minervachain.org/explorer` shows it on the home page and the charts page. Testnet MRV has no value, so this figure is a check of the mechanism, not of
the supply.

## 6. Bridge inventory per ledger category

The vaults expose their ledgers on-chain (`bridge/`):

- Remote-chain `MRVBridgeLiquidityVault.ledger()`: `lp`, `protocol`, `queuedWithdrawals`,
  `reserved`, `balance`, with `balance == lp + protocol + queuedWithdrawals` and
  `reserved <= lp + protocol`.
- Minerva `MinervaNativeBridgeVault.ledger()`: `lpInventory`, `protocolInventory`, `escrow`,
  `balance`, with `balance == lpInventory + protocolInventory + escrow` (escrow is the outstanding
  refund liability). On mainnet the bridge reserve of section 3 is the initial `protocolInventory`.
- Remote-chain deposit adapter: `balance == escrowedMRV + settledLpMRV + settledProtocolMRV`.

These identities are fuzzed by `LedgerInvariants.t.sol`.

Live deployments (test tokens only, 2026-12-04): Minerva testnet 77138 vault
`0x3Fb3777e302e2d9bfea2C70F7BC70fC43ee8682b` holding 1,000 test MRV (guardian quorum verified by ML-DSA-65 since
2026-12-04; the first vault `0xda32fDd8f5C7B867f21FB5743EB06E779Afc4abF` is retired with its locks paused), paired with the Robinhood
Chain Testnet (46630) vault `0xd61cefD46eA650325Cf998387E8d7e9019d66106` and deposit adapter
`0xA0062579a7Ad9029714821570b317399BcC4beC9` over a test MRV token
`0xCb5FBF52477dB34cF4744421717d7ea42B3f78eB`; records in `bridge/deployments/`.

Robinhood Chain mainnet (4663): the bridge contracts for the MRV token of section 2 were deployed on
2026-12-04 (deposit adapter `0xB0E7dF10A93F4cbb49AF21CD433cFF661A19cD9e`, liquidity vault
`0xA69b9c5c46431C746a0761c8D1F48452c39D999a`; `bridge/deployments/robinhood.json`, sources verified on
Sourcify). Deposits opened on 2026-12-04 when the Minerva mainnet (77139) launched with the native vault
`0x...0303` holding the reserve; the relayer runs on the mainnet host. Since the same day releases up to
1,000 MRV take the instant lane (paid after one Robinhood Chain block, at most 5,000 MRV of such
releases outstanding before finality); larger deposits wait for the rollup's finalized tag. The Robinhood liquidity vault
holds 0 MRV until liquidity is added, so native MRV cannot yet leave Minerva. No MRV has crossed the
bridge at the time of writing.

## 7. Long-run security budget

After block 630,000,000 the scheduled issuance is zero. Security then rests on fees alone:
priority fees plus 30 % of base fees to miners, 70 % of base fees burned (D8, implemented). The
split changes the miner share of fees, not the 21,000,000 MRV issuance.
