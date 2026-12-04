# Minerva

Minerva is a mineable Proof-of-Work Layer 1 with post-quantum accounts. Every account is a
smart account controlled by an ML-DSA-65 key, the node authorizes transactions natively
(`MinervaPQTxV1`, type `0x4D`), addresses stay `0x`, contracts run on the EVM, and MRV, the
native coin, moves to and from Ethereum through a liquidity-backed bridge with explicit ledgers.
There is no EOA anywhere: no user, miner reward, treasury, service or admin address is an ECDSA
key.

## Layout

The code lives in three repositories under [github.com/MinervaQuantum](https://github.com/MinervaQuantum);
this repository holds the overview and the programme documents.

| Repository | Check out as | What it is |
|---|---|---|
| [minerva-network](https://github.com/MinervaQuantum/minerva-network) | `network/` | The Minerva node (`minerva-geth`, a CoreGeth fork), account and system contracts, SDK, chain config, devnet tooling, testnet launch tooling, release tooling |
| [minerva-bridge](https://github.com/MinervaQuantum/minerva-bridge) | `bridge/` | The Minerva bridge: Ethereum and Minerva vaults with explicit ledgers, guardian-attested cancellation and settlement, time-weighted ETH rewards, relayer, indexer, web app |
| [minerva-wallet](https://github.com/MinervaQuantum/minerva-wallet) | `wallet/` | Minerva Wallet: mobile (Expo), browser extension (Plasmo) and desktop (Tauri) apps with the `@minerva/evm` and `pq-crypto` packages |
| [minerva](https://github.com/MinervaQuantum/minerva) (this one) | `docs/`, `gitbook/` | Programme documents (the bridge accounting and rewards specification and the supply statement) and the public documentation site (`gitbook/`, synced to GitBook) |

The wallet and the bridge link packages from the network repository by relative path
(`../network/packages/...`), so clone the three side by side under those directory names:

```sh
git clone https://github.com/MinervaQuantum/minerva-network network
git clone https://github.com/MinervaQuantum/minerva-bridge bridge
git clone https://github.com/MinervaQuantum/minerva-wallet wallet
```

## Networks

| Profile | Chain ID | Where |
|---|---|---|
| `minerva-devnet` | 77137 | local: `pnpm devnet:start` in `network/` |
| `minerva-testnet` | 77138 | `https://testnet.minervachain.org` (RPC `/rpc`, faucet `/faucet`, PQ relayer `/pq-dev/send-raw`); genesis `0x364c9c46...af38` (relaunched 2026-10-23), bootnode and genesis file in `network/clients/minerva-node/config/minerva-testnet/` and at the site root |
| `minerva-mainnet` | 77139 | `https://mainnet.minervachain.org` (RPC `/rpc`, PQ relayer `/pq-dev/send-raw`, bridge `/bridge`, Blockscout at `blockscout-mainnet.minervachain.org`); launched 2026-12-04, genesis `0xc6c1ed20...7dd07`, two bootnodes in `network/clients/minerva-node/config/minerva-mainnet/` and at the site root |

## MRV token

The only MRV token contract Minerva recognises is on Robinhood Chain (chain id 4663):
`0xBCc08d83dEFafd003ec20dBAB1De2bf9E9E5E880` (name Minerva, symbol MRV, 18 decimals, total supply
994,141,665 MRV). Explorer: https://robinhoodchain.blockscout.com/token/0xBCc08d83dEFafd003ec20dBAB1De2bf9E9E5E880.
Website: https://minervachain.org/token/. At Minerva mainnet genesis a bridge reserve of the same
amount is locked in the native bridge vault, so every ERC-20 MRV redeems for native MRV one for one;
the total supply is 1,016,141,665 MRV (reserve + 21,000,000 mined + 1,000,000 migration reserve).
See [docs/05-supply-statement.md](docs/05-supply-statement.md). Any other contract named Minerva or
MRV, on any chain, is unrelated. The bridge contracts on Robinhood Chain Testnet use a separate
test token (`bridge/deployments/robinhood-testnet.json`).

Protocol constants: transaction type `0x4D`; ML-DSA-65 verifier precompile `0x...4D00` and
`MINERVA_TX_CONTEXT` `0x...4D01` (Minerva reserves `0x...4D00` to `0x...4DFF`); system contracts
`0x...0201` to `0x...0205` (security modes, account readiness, account factory, account control
registry, migration reserve); signing context `MINERVA_PQ_TX_V1`; RPC namespace `minerva_*`;
native coin MRV with 18 decimals.

## Status (2026-10-22)

| Rule | Where | Evidence |
|---|---|---|
| Only `MinervaPQTxType` (0x4D) transactions are valid in a block after activation | `core/minerva.go`, block validator, state processor | `eth_sendRawTransaction` of an EIP-1559 tx refused on the devnet; chain-config fork, no environment variable |
| ML-DSA-65 precompile at `0x...4D00`, activated by fork block | `core/vm/contracts_minerva.go` | `TestMinervaPrecompileActivatesByForkBlock`; `executePQ` smoke |
| Key rotation revokes the old key on the native path | `AccountControlRegistry` (0x...0204), `core/minerva.go`, state transition, txpool | `TestMinervaRotatedOutKeyIsRejectedOnNativePath`; live rotation smoke |
| Device keys: registry key set, zero-value self-calls only at consensus, scopes enforced by `executeNative` via `MINERVA_TX_CONTEXT` (0x...4D01), final revocation | registry, account contract, `core/minerva.go`, `core/vm` | Foundry scope tests, `TestMinervaDeviceKeyNativePath`, live `devnet:pq-device-key-smoke` and wallet `devnet:device-acceptance` |
| A counterfactual account can deploy itself with its own gas | `core/vm/evm.go` factory CREATE2 rule | `TestMinervaFactoryCreate2AtAddressWithNonce`; live rotation smoke |
| Emission is the published schedule, exactly, with no uncle rewards and no difficulty bomb; 30 % of the base fee to the miner, 70 % burned | genesis `blockReward`, `params/mutations/rewards.go` | devnet pays 1.0 MRV per block; `docs/05-supply-statement.md` |
| `MinervaPQTxV1` envelope with `pqAlgorithm` and `policyVersion`, constant context | node, encoder, SDK, wallet | golden vector shared by Go and TypeScript tests; wallet smokes |
| Bridge: explicit ledgers with invariants, guardian-attested cancellation and settlement, no timer refunds, time-weighted rewards | `bridge/contracts`, relayer, web app | 42 Foundry tests incl. invariant fuzzing; relayer tests; web smoke; deployed on Minerva testnet 77138 and Robinhood Chain Testnet 46630 on 2026-12-03 with guardians 2 of 3 (`bridge/deployments/`) |
| Node health: `minerva doctor` and `minerva_networkInfo` | `cmd/geth/minervacmd.go`, `internal/ethapi` | unit tests per failure mode; live devnet run 9 pass / 0 fail |
| Reproducible release builds and SSH-signed checksums | `network/scripts/release/` | two builds, identical SHA-256 (`network/docs/release-process.md`) |

Run it:

```sh
cd network
pnpm install --offline            # or plain pnpm install
pnpm coregeth:build
pnpm contracts:test
pnpm devnet:start                 # minerva-devnet, chain 77137
pnpm node:doctor                  # minerva doctor against the local node
pnpm devnet:pq-native-raw-smoke
pnpm devnet:pq-smoke
pnpm devnet:pq-rotation-smoke     # self-deploy, rotate, old key refused, new key works
pnpm devnet:pq-device-key-smoke   # enrol a scoped device key, scope hits and misses, revoke
pnpm devnet:migration-smoke       # migration reserve claim path + fee split reconciliation
pnpm testnet:minerva:material && pnpm testnet:minerva:preflight   # testnet launch material and checks
pnpm devnet:stop
```

Wallet smokes (faucet and PQ relayer running: `pnpm --filter @minerva/faucet-api dev`,
`pnpm --filter @minerva/pq-relayer-api dev`):

```sh
MINERVA_WALLET_DIR=../wallet EXPO_PUBLIC_MINERVA_CHAIN_ID=77137 bash scripts/devnet/wallet-pq-smoke.sh
MINERVA_WALLET_DIR=../wallet EXPO_PUBLIC_MINERVA_CHAIN_ID=77137 bash scripts/devnet/wallet-pq-rotate-smoke.sh
MINERVA_WALLET_DIR=../wallet EXPO_PUBLIC_MINERVA_CHAIN_ID=77137 bash scripts/devnet/wallet-pq-device-smoke.sh
```

Bridge: `cd bridge && forge test --root contracts` and `pnpm -r test`.

Go tests for the node run from `network/clients/minerva-node/coregeth` with `GOWORK=off` (the
build scripts set this and pin `CGO_CFLAGS=-std=gnu17` for the vendored blst bindings on GCC 15).
Four upstream `cmd/geth` console tests (`TestConsoleWelcome`, `TestAttachWelcome`,
`TestGethStartupLogs`, `TestConsoleCmdNetworkIdentities`) expect the go1.22.0 banner and fail on
go1.22.12; they are unrelated to Minerva changes.

Live: the Minerva testnet (chain 77138) runs at `https://testnet.minervachain.org` (RPC `/rpc`,
faucet `/faucet`, PQ relayer `/pq-dev/send-raw`; bootnode and genesis published there and in
`network/clients/minerva-node/config/minerva-testnet/`). It was relaunched on 2026-10-23 from a
genesis built from these sources with metadata-free contract bytecode; wallets older than 0.1.2
talk to the previous chain and must be updated. Minerva Wallet (Android APK, Linux
desktop, Chrome and Firefox extensions, web export) is published under
`https://testnet.minervachain.org/downloads/` with signed checksums; macOS, Windows and iOS builds
need a hosted build runner. Still open: the PQ node identity and hybrid transport prototype
(design in `network/docs/architecture/pq-networking.md`), a second bootnode, the explorer, and the
public web copy.

## Documents

1. [docs/03-bridge-accounting-and-rewards-spec.md](docs/03-bridge-accounting-and-rewards-spec.md):
   bridge ledgers, invariants, safe cancellation, time-weighted ETH rewards (built in `bridge/`).
2. [docs/05-supply-statement.md](docs/05-supply-statement.md): the supply statement reconciled
   from the emission schedule in code, with the published allocations still to implement.

## License

MIT, see [LICENSE](LICENSE). The node under `network/clients/minerva-node/coregeth/` is a fork of
CoreGeth and keeps its own licences: LGPL-3.0 for the library (`COPYING.LESSER`) and GPL-3.0 for
the binaries (`COPYING`).
