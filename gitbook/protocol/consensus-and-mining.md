# Consensus, mining and emission

Minerva is a sovereign Proof-of-Work chain. Ordering and finality come from Ethash-family mining; account security comes from ML-DSA-65. The two are independent: a 51 % attack can reorder transactions but cannot forge one.

## Parameters

| | |
|---|---|
| Algorithm | Ethash (CoreGeth), CPU-mineable |
| Block gas limit | 30,000,000 |
| Genesis difficulty | `0x600000` (6,291,456); adjusts from there |
| Block reward | 1 MRV, halving every 10,500,000 blocks, zero from block 630,000,000 |
| Uncle rewards | none; the block winner receives the whole reward |
| Difficulty bomb | disposed at genesis |
| Fees | EIP-1559; miner receives the priority fee plus 30 % of the base fee, 70 % of the base fee is burned |

The difficulty retargets with the standard Ethash rule. With the two launch miners the first blocks came every 1–2 seconds and the difficulty has been climbing since; block times settle towards the Ethash target as hashrate stabilises. The explorer's charts page shows average block time and difficulty per day.

## Rewards go to a Minerva account

The `etherbase` passed to the miner is only a recipient address. Consensus credits the block reward and the miner's fee share to that address directly, so the account needs no key on the mining machine. Create the account in Minerva Wallet (or with the SDK) and give the node its `0x` address. The address exists before any transaction, so a brand-new account works.

Block rewards accumulate as balance on a counterfactual account; spend them from the wallet like any other MRV.

## Finality in practice

Minerva has probabilistic finality. Guidance used by the project's own services:

| Context | Confirmations |
|---|---|
| Wallet display | 1 block shows the transaction; the explorer shows the depth |
| Bridge fast lane (releases up to 1,000 MRV) | closed for Minerva to Robinhood Chain while mining is concentrated; Robinhood Chain to Minerva still uses it |
| Bridge standard lane | 360 Minerva blocks (about an hour) on the mainnet relayer since 6 December 2026, raised from 12 because one miner holds most of the hashrate; the relayer re-reads the source receipt immediately before paying |
| Exchanges and custodians | choose by value, as on any Proof-of-Work chain |

## Mining status over RPC

| Method | Returns |
|---|---|
| `minerva_getMiningStatus` | whether this node mines, threads, etherbase |
| `minerva_getDifficulty` | current difficulty |
| `minerva_getHashrate` | the node's own hashrate |
| `minerva_getNetworkSecurityStatus` | which Minerva forks apply to the next block |

How to mine is in [Run a miner](../node/run-a-miner.md).
