# Networks and endpoints

Minerva has one mainnet and one public testnet. Both run the same rules from block 0: native-only transactions, the ML-DSA-65 precompile, account control and the emission schedule. A local devnet with the same rules can be started from the network repository.

## Mainnet

| | |
|---|---|
| Name | Minerva |
| Chain id / network id | `77139` (`0x12d53`) |
| Currency | MRV, 18 decimals |
| JSON-RPC | `https://mainnet.minervachain.org/rpc` (POST only, rate limited) |
| PQ relayer | `https://mainnet.minervachain.org/pq-dev/send-raw` (raw `0x4D` transactions), `/pq-dev/account`, `/pq-dev/status` |
| Explorer | `https://mainnet.minervachain.org/explorer` |
| Blockscout | `https://blockscout-mainnet.minervachain.org` (independent, upstream Blockscout against an archive node) |
| Indexer API | `https://mainnet.minervachain.org/api/indexer` |
| Bridge | `https://mainnet.minervachain.org/bridge` |
| Genesis | `https://mainnet.minervachain.org/genesis.json`, hash `0xc6c1ed201cf79b13116217843a4711628f02d58bedfa4100a7fb3b4385f7dd07` |
| Bootnodes | `https://mainnet.minervachain.org/bootnodes.json` (two enodes, listed in [Join the mainnet](../node/join-mainnet.md)) |
| Launched | 2026-12-04 03:00 UTC |
| Faucet | none |

## Testnet

| | |
|---|---|
| Name | Minerva Testnet |
| Chain id / network id | `77138` (`0x12d52`) |
| Currency | MRV (test, no value), 18 decimals |
| JSON-RPC | `https://testnet.minervachain.org/rpc` |
| Faucet | `https://testnet.minervachain.org/faucet` (page), `POST /faucet/request`, pays 1 MRV and can deploy the account |
| PQ relayer | `https://testnet.minervachain.org/pq-dev/send-raw` |
| Explorer | `https://testnet.minervachain.org/explorer` |
| Blockscout | `https://blockscout.minervachain.org` |
| Indexer API | `https://testnet.minervachain.org/api/indexer` |
| Genesis | `https://testnet.minervachain.org/genesis.json`, hash `0x364c9c46ce915db7a4bbd746fabbab83a07ae3626773830090b4704a9799af38` |
| Bootnode | `enode://4137d64994dc7bc3d4cb86df2cfe7958ee8c55d004dc716594301b82b237734c0ed34a77853274884753f24bac653dec9232f01ad8789f14eaed8c826961fe16@148.113.213.71:30303` |
| Relaunched | 2026-10-23 |

Two independent explorers index each network: the Minerva explorer over the project's indexer, and an unpatched upstream Blockscout over a dedicated archive node, so anyone can cross-check one against the other.

![Blockscout for the mainnet](../.gitbook/assets/blockscout-mainnet.png)

## Devnet

| | |
|---|---|
| Chain id | `77137` |
| Where | your machine: `pnpm devnet:start` in the network repository, RPC at `http://127.0.0.1:8545` |

See [Run a local devnet](../build/local-devnet.md).

## Robinhood Chain

The MRV ERC-20 and the remote side of the bridge live on Robinhood Chain, an Arbitrum Orbit rollup on Ethereum (chain id `4663`, testnet `46630`). Minerva does not run that chain; the bridge contracts there are listed under [Contract addresses](../bridge/contract-addresses.md).

## Add Minerva to an EVM wallet

Minerva accounts are ML-DSA-65 smart accounts, so an ECDSA wallet such as MetaMask cannot sign Minerva transactions. It can still **read** the chain (balances, blocks, contract calls) if you add the network manually:

| Field | Mainnet | Testnet |
|---|---|---|
| Network name | Minerva | Minerva Testnet |
| RPC URL | `https://mainnet.minervachain.org/rpc` | `https://testnet.minervachain.org/rpc` |
| Chain id | 77139 | 77138 |
| Currency symbol | MRV | MRV |
| Block explorer | `https://mainnet.minervachain.org/explorer` | `https://testnet.minervachain.org/explorer` |

For signing, use [Minerva Wallet](../wallet/install.md) or the [SDK](../build/sdk-quickstart.md).
