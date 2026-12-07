# Roadmap

Updated 6 December 2026. This page is generated from the same data as [minervachain.org/roadmap](https://minervachain.org/roadmap/).

Mainnet has been live since 4 December 2026. The roadmap lists the work in order and says what done means for each item. It carries no dates for anything that is not scheduled.

## Where the network stands

01. **Testnet** (complete). Chain 77138, relaunched on 23 October 2026. It stays up for development.
02. **Mainnet** (complete). Chain 77139, launched on 4 December 2026 with the wallet, two explorers and the bridge.
03. **Hardening** (current). Releases, monitoring and evidence brought to the level a live network needs.
04. **Open participation** (next). Independent operators, outside review and standard developer tooling.
05. **Protocol upgrades** (later). Work that waits on a network upgrade, a decision or something outside the project. Rule changes ship as a named fork.

## Now

Work in hand since launch. A short list on purpose: an item leaves when its done line is true.

### Current wallet on every channel

*Wallet.* Version 0.5.2 is a direct download today. The Chrome Web Store listing and the macOS and Windows builds are still at 0.2.1.

**Done when:** The Chrome Web Store, the GitHub release and the download page serve the same version.

[Downloads](https://testnet.minervachain.org/downloads/0.5.2/)

### Mainnet source and a tagged node release

*Network.* The public node, bridge and wallet repositories lag the launch, and operators build the node from source because no tagged release exists.

**Done when:** The repositories hold the mainnet genesis and deployment records, and a tagged node release is published with signed checksums.

[Repositories](https://github.com/MinervaQuantum)

### Steadier blocks and public mining figures

*Network.* Block times have swung either side of the 12 second target since launch, from under 5 seconds to well over 30, while difficulty follows large swings in hashrate from a handful of miners.

**Done when:** Block time holds near the target over a full day, and hashrate and blocks by miner are published.

[Explorer charts](https://mainnet.minervachain.org/explorer/charts)

### Bridge capacity and accurate status

*Bridge.* Transfers to Robinhood Chain can only pay out what the vault there holds, and the bridge API still reports placeholder liquidity figures.

**Done when:** The app shows capacity, pause state and refunds read from the chain, and the API serves on-chain figures.

[Bridge status and risk](https://minervachain.org/bridge/)

### Documents in line with mainnet

*Docs.* Several pages still describe the state before launch, and the Core v1 evidence was recorded before the mainnet build.

**Done when:** No page labels mainnet data as testnet data or describes a mainnet component as pending, and Core v1 lists a verification run on the mainnet build.

[Core v1 evidence](https://minervachain.org/core-v1/)

### Hash-based accounts (MHL-1)

*Network.* A second account key type whose security rests on keccak256 alone, chosen at account creation. Consensus binds each one-time key to the account nonce, so none can be used twice. Built and tested; scheduled on the testnet at block 307,000.

**Done when:** Mainnet activates the minervaHashLadder upgrade at an announced block, and Minerva Wallet creates, sends from and rotates hash-based accounts there.

[How it works](https://docs.minervachain.org/protocol/hash-based-accounts)

## Next

Defined work, in rough order. No dates.

### Bridge administration behind a multisig

*Security.* The Robinhood Chain bridge contracts are administered by a single key today. Administration moves to a multisig with a time delay and separate roles.

**Done when:** The admin address on the explorer is a multisig, and the guardian set and rotation procedure are published.

### Operator keys held offline

*Security.* Today one operator holds the admin key, which also controls the migration reserve, and the guardian keys; the relayer signs guardian attestations itself. The keys move to separate holders.

**Done when:** Guardians sign on their own machines, and the custody arrangement is documented.

### Independent security review

*Security · No reviewer yet.* Nothing has been reviewed by an outside party. The scope covers the bridge contracts, the account contracts, the verifier precompile and the wallet signing path.

**Done when:** A report by a named reviewer is published in full.

### Multi-node verification

*Network.* Restart, resync and reorg tests across independently run nodes, a block-import test and FIPS 204 known-answer vectors.

**Done when:** Core v1 areas move from locally tested to multi-node verified, with the logs published.

[Core v1 evidence](https://minervachain.org/core-v1/)

### Independent operators

*Network.* Both bootnodes are run by the project today.

**Done when:** The published bootnode list includes nodes run by third parties.

### Signed installers and a Firefox listing

*Wallet.* The macOS and Windows builds are not code-signed, so Gatekeeper and SmartScreen warn on first launch, and the Firefox extension is a zip loaded as a temporary add-on.

**Done when:** macOS and Windows installers pass the system signature check, and the extension is listed on Firefox Add-ons.

### The same wallet features on every platform

*Wallet.* The mobile and desktop app still deploy accounts through the testnet faucet, so key rotation and device keys do not work there on mainnet; the extension and the mobile app use different Recovery Kit formats, and only the extension restores from its first screen.

**Done when:** A Recovery Kit made on one platform restores on the others.

### Deploying contracts with standard tools

*Build.* Today forge script --broadcast and Hardhat signers cannot broadcast on Minerva, the wallet provider refuses contract deployments, and an SDK client without a network name targets the testnet.

**Done when:** A forge script --broadcast or Hardhat deployment reaches mainnet by following the documentation, and the SDK defaults to mainnet.

## Later

Designed or under research. Each item waits on a network upgrade, a decision or something outside the project, and may change.

### Gas model for ML-DSA verification

*Network · Needs a fork.* Replaces the flat 250,000 gas placeholder with a measured cost.

### Post-quantum node identity and transport

*Network · Needs a fork.* ML-DSA-65 node certificates and a hybrid ML-KEM-768 handshake. A design exists, no code yet. Testnet first.

### Guardian recovery

*Wallet · Decision open.* Specified. It changes the account contract, and how it reaches existing mainnet accounts is undecided.

### Post-quantum control on the Robinhood Chain side

*Bridge.* Guardians there use secp256k1 today. This depends on what the remote chain supports.

### Migration reserve claims

*Token · Decision open.* The contract is live with 1,000,000 MRV. Eligibility is undecided and no claim root is published.

### Mobile app stores and an iOS build

*Wallet.* Follows an external review and stronger recovery, per the wallet's own release checklist.

### Session keys, emergency rotation, passkeys

*Wallet · Design phase.* Design documents only.

## Network upgrades

**No network upgrade is scheduled.**

A rule change ships as a named fork with a block number. It is announced in advance with a signed release. It is never a silent edit.

| | |
| --- | --- |
| Forks at genesis | all four protocol forks, block 0 |
| Forks since genesis | none |
| Would need a fork | ML-DSA gas model · node identity and transport · hash-based accounts (scheduled on testnet) |

## Shipped

Newest first. Every line links to something you can check. The full record is in the [changelog](https://docs.minervachain.org/reference/changelog).

| Date | What | Proof |
| --- | --- | --- |
| 2026-12-07 | Minerva Wallet 0.5.2: Earn tab with the bridge pool, your position and your referral link | [Changelog](https://docs.minervachain.org/reference/changelog) |
| 2026-12-07 | Bridge referrals: 10 % of the fee, paid weekly, recorded on-chain | [Refer](https://mainnet.minervachain.org/bridge/refer) |
| 2026-12-07 | Bridge stats page and public read API | [Stats](https://mainnet.minervachain.org/bridge/stats) |
| 2026-12-07 | Liquidity providers in the bridge app: deposit, withdraw, and 50 % of every bridge fee weekly | [Liquidity](https://mainnet.minervachain.org/bridge/liquidity) |
| 2026-12-06 | Minerva Wallet 0.5.1: Android styling fix | [Changelog](https://docs.minervachain.org/reference/changelog) |
| 2026-12-06 | Minerva Wallet 0.5.0: new design, USD values and a second pre-signing check | [Changelog](https://docs.minervachain.org/reference/changelog) |
| 2026-12-06 | Minerva Wallet 0.4.0: hash-based accounts and hedged ML-DSA-65 signing | [Changelog](https://docs.minervachain.org/reference/changelog) |
| 2026-12-05 | Public documentation site | [docs.minervachain.org](https://docs.minervachain.org/) |
| 2026-12-05 | Minerva Wallet 0.5.2: first send from a new mainnet account | [Downloads](https://testnet.minervachain.org/downloads/0.5.2/) |
| 2026-12-05 | Check-it-yourself page: reserve and verifier calls with expected answers | [Check it yourself](https://minervachain.org/verify/) |
| 2026-12-05 | Minerva Wallet 0.3.1: network switch in the extension | [Changelog](https://docs.minervachain.org/reference/changelog) |
| 2026-12-04 | SDK 0.4.0 with mainnet support | [npm](https://www.npmjs.com/package/@minervaquantum/sdk) |
| 2026-12-04 | Minerva Wallet 0.3.0: mainnet by default | [Changelog](https://docs.minervachain.org/reference/changelog) |
| 2026-12-04 | Bridge open on mainnet in both directions, fast lane up to 1,000 MRV | [Native vault](https://mainnet.minervachain.org/explorer/address/0x0000000000000000000000000000000000000303) |
| 2026-12-04 | Mainnet launch, chain 77139: RPC, explorer and Blockscout | [Mainnet genesis block](https://mainnet.minervachain.org/explorer/block/0) |
| 2026-12-04 | ML-DSA-65 guardian verifier for the bridge, in the mainnet genesis | [Contract addresses](https://docs.minervachain.org/bridge/contract-addresses) |
| 2026-12-03 | Supply fixed at 1,016,141,665 MRV, token page | [Token page](https://minervachain.org/token/) |
| 2026-12-03 | Bridge on the testnet pairing, first round trip | [Release transaction](https://testnet.minervachain.org/explorer/tx/0xb31ae79c75274a6c79e04ce344620b8c80c0966ed3be3417710cf3c4cc4e100c) |
| 2026-11-29 | SDK packages on npm | [npm](https://www.npmjs.com/package/@minervaquantum/sdk) |
| 2026-11-26 | Source published on GitHub, four repositories | [GitHub](https://github.com/MinervaQuantum) |
| 2026-11-19 | Chrome Web Store listing | [Store listing](https://chromewebstore.google.com/detail/minerva-wallet/iegidkffkmhmbmdhckcgdcphjkakjjno) |
| 2026-11-08 | First application contracts deployed with native post-quantum transactions | [Deployment transaction](https://testnet.minervachain.org/explorer/tx/0x0c2fdb02cbe22733e362dce54f0511abd84bd5ddc888f7a27af2dd72121391af) |
| 2026-11-07 | minervachain.org and the public indexer API | [Indexer API](https://testnet.minervachain.org/api/indexer/stats) |
| 2026-10-23 | Testnet relaunch, chain 77138, and Minerva Wallet 0.1.2 | [Testnet genesis block](https://testnet.minervachain.org/explorer/block/0) |

## What this roadmap does not promise

* No dates. Order and maturity only, except for a scheduled network upgrade.
* Nothing about price, listings, markets or returns.
* No independent review or audit has taken place. Nothing here has been examined by a party outside the project.
* Items under Later can change or be dropped. The list of changes to this page records it when they do.
* Migration reserve eligibility and further chains are undecided.

## Changes to this page

* 2026-12-05: Page published.
* 2026-12-05: Shipped log: check-it-yourself page added.
* 2026-12-06: Hash-based accounts moved from Later to Now: built, and scheduled on the testnet at block 307,000.
* 2026-12-06: Shipped log: Minerva Wallet 0.4.0.
* 2026-12-06: Shipped log: Minerva Wallet 0.5.0.
* 2026-12-06: Shipped log: Minerva Wallet 0.5.1.
* 2026-12-07: Liquidity providers moved from Next to Shipped: the liquidity page and the weekly 50 % fee share are live.
* 2026-12-07: Shipped log: bridge stats, bridge referrals and Minerva Wallet 0.5.2.
