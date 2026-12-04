---
description: Minerva is a mineable Proof-of-Work Layer 1 where every account is a post-quantum smart account.
---

# What is Minerva

Minerva is a mineable Proof-of-Work Layer 1 with post-quantum accounts. It runs the Ethereum Virtual Machine, uses ordinary `0x` addresses, and pays miners in MRV, its native coin. What sets it apart is the account layer: **there is no externally owned account (EOA) anywhere on the chain**. Every account, including miner rewards, the bridge, and the protocol's own admin roles, is a smart account controlled by an ML-DSA-65 key, the lattice-based signature scheme standardised by NIST in FIPS 204.

## The three ideas

**Post-quantum accounts by default.** A Minerva account is a contract at a deterministic `CREATE2` address bound to the owner's ML-DSA-65 public key. You get the address the moment you create a key, before anything is deployed, and it never changes through key rotation or recovery. The node verifies the ML-DSA-65 signature itself, through a precompile, before any state changes.

**A native transaction type, not a relayer trick.** Minerva transactions are type `0x4D` (`MinervaPQTxV1`). The sender is the smart account, gas is charged to the smart account, and the consensus rules reject the legacy Ethereum transaction types `0x00`, `0x01` and `0x02`. There is no ECDSA gas payer behind the scenes, so breaking ECDSA alone cannot move funds on Minerva.

**Proof of Work, open to anyone.** Blocks are mined with Ethash-family Proof of Work. Rewards start at 1 MRV per block and halve every 10,500,000 blocks, for a total of 21,000,000 mined MRV. Any computer that can run the node can mine, and the block reward goes to a Minerva account you control, never to a key on the server.

## Where MRV comes from

MRV existed as an ERC-20 on Robinhood Chain before the Minerva chain had a mainnet. Minerva honours that issuance rather than competing with it: the full ERC-20 supply, 994,141,665 MRV, is locked at genesis in the native bridge vault and is released one for one as ERC-20 MRV is escrowed on Robinhood Chain. Together with mined issuance and a 1,000,000 MRV migration reserve, the total supply is **1,016,141,665 MRV**. See [MRV and supply](introduction/mrv-token.md).

## Status

| | |
|---|---|
| Mainnet | chain id **77139**, launched 2026-12-04 |
| Testnet | chain id **77138**, live since 2026-10-23 |
| Wallet | Minerva Wallet 0.3.2 for Chrome, Firefox, Android and Linux; macOS and Windows desktop builds follow each tagged release |
| SDK | `@minervaquantum/sdk` 0.4.0 on npm |
| Bridge | Robinhood Chain to Minerva open; Minerva to Robinhood Chain limited by vault liquidity |

## Where to go next

* Using Minerva: start with [Install Minerva Wallet](wallet/install.md), then [Bridge MRV to Minerva](wallet/bridge-to-minerva.md).
* Building on Minerva: [SDK quickstart](build/sdk-quickstart.md) and [Integrate a dapp](build/dapp-integration.md).
* Running the network: [Join the mainnet as a node](node/join-mainnet.md) and [Run a miner](node/run-a-miner.md).
* Understanding the design: [Post-quantum accounts](protocol/pq-accounts.md) and the [security claim](introduction/security-claim.md).

Source code is public at [github.com/MinervaQuantum](https://github.com/MinervaQuantum). The chain's own facts pages at [mainnet.minervachain.org](https://mainnet.minervachain.org/) and [testnet.minervachain.org](https://testnet.minervachain.org/) publish the genesis files and bootnodes that everything in these docs refers to.
