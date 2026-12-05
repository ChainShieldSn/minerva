# Changelog

## Minerva Wallet

### 0.4.0 (2026-12-06)

* **Hash-based accounts (MHL-1).** Creating an account now offers a second key type, whose security rests on keccak256 alone. It is available on a network where the `minervaHashLadder` upgrade is active: the testnet from block 307,000; mainnet is not scheduled. A hash-based key signs transactions only, 65,536 per key, and is rotated in place keeping the address; the Security screen shows how many signatures are left. A pending transaction from such an account cannot be sped up or cancelled, by design. See [Hash-based accounts](../protocol/hash-based-accounts.md).
* **Hedged ML-DSA-65 signing.** Every signature now mixes in fresh randomness, as FIPS 204 recommends. Nothing changes for the network.

### 0.3.2 (2026-12-05)

* **Spending from a fresh mainnet account works.** A counterfactual account used to be deployed through the faucet before its first send, and the mainnet has no faucet, so the first send from any new mainnet account failed with "Failed to fetch". Counterfactual accounts now send directly: the native transaction carries the call itself, as the node has always allowed at policy version 0. Extension, mobile and desktop sends, dapp transactions, speed-up and cancel all take this path until the account is deployed.
* Deployment is self-paid where there is no faucet (a direct call to the account factory) and runs automatically before a key rotation.

### 0.3.1 (2026-12-05)

* **Extension: network switch at runtime.** The popup header has a network picker (Minerva, Minerva Testnet) and the dapp provider follows it: `eth_chainId`, RPC passthrough and every signature use the active network; `wallet_switchEthereumChain` and `wallet_addEthereumChain` accept both built-in networks; connected sites receive `chainChanged`. Before this, a build was pinned to one chain and the bridge showed "Minerva Wallet only supports chain 0x12d52 in this build".

### 0.3.0 (2026-12-04)

* **Minerva mainnet by default** in all three wallets. The testnet stays a built-in network.
* Account addresses are identical on both networks, so a testnet account carries over unchanged.
* Built against `@minervaquantum/chain-config` 0.2.0, `@minervaquantum/pq-native-tx` 0.1.2 and `@minervaquantum/sdk` 0.4.0.

Earlier versions (0.1.2 to 0.2.1) are listed at `https://testnet.minervachain.org/downloads/`.

## SDK

### `@minervaquantum/sdk` 0.4.0, `chain-config` 0.2.0, `pq-native-tx` 0.1.2 (2026-12-04)

* Mainnet (77139) metadata, RPC, explorer and genesis hash constants.
* `createMinervaClient({ networkName: "mainnet" })`. A client without `networkName` still targets the testnet in this release.
* `signMinervaPQTxV1` accepts chain id 77139.

## Network

### Mainnet launch (2026-12-04)

* Chain 77139 launched at 03:00 UTC from genesis `0xc6c1ed20…7dd07` with two bootnodes and miners.
* Genesis allocations: 994,141,665 MRV bridge reserve in the native vault, 1,000,000 MRV migration reserve, nothing else.
* Bridge contracts on Robinhood Chain opened for deposits the same day; fast lane enabled (1,000 MRV per transfer, 5,000 MRV exposure).

### Testnet relaunch (2026-10-23)

* Chain 77138 relaunched from a genesis built with metadata-free contract bytecode, so source edits no longer move system-contract code or account addresses.

## Bridge web app

* 2026-12-05: the minimum shown and enforced is the net minimum grossed up for the fee (1.00301 MRV); deposits are simulated before sending; a reverted deposit is shown as Reverted instead of waiting for the relayer; the To row shows the recipient's destination balance.
