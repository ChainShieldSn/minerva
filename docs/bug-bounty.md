# Bug bounty

Find a security bug in Minerva and we will pay you for it. The bounty covers the whole project: the chain, the bridge, the wallet and the services around them.

## Rewards

There are three rewards: $5,000 for Critical bugs, $2,500 for Medium and $1,000 for Minor. They are fixed amounts in US dollars. We pay in USDG on Robinhood Chain, or in MRV at the average pool price of the 7 days before payment if you prefer.

One root cause earns one reward, even if it shows up in several places. If two people report the same bug, the first complete report wins.

## What each severity means

### Critical: $5,000

Bugs that can lose or create funds, or break the chain.

- Taking MRV out of either bridge vault without a valid transfer and valid guardian signatures.
- Creating MRV out of nothing: minting ERC-20 MRV, releasing native MRV that was never deposited, or paying a bridge transfer twice.
- Moving funds from a Minerva account without its ML-DSA-65 signature, or with a key that was rotated out or revoked.
- A consensus bug that splits the chain or gets a block that breaks the rules accepted.
- Locking user or LP funds in the bridge so they can never be withdrawn.
- Extracting a seed phrase or private key from Minerva Wallet, or making the wallet sign something other than what it showed the user.

### Medium: $2,500

Bugs that harm users or stop the network, without a direct loss of funds.

- Replaying a bridge message or a Minerva transaction on another chain, in the other direction or a second time, where it has an effect.
- Freezing the bridge or delaying transfers well past their deadline, using only what an outside user can do.
- Crashing or stalling nodes with a cheap transaction, block or network message.
- Taking LP fee-share or referral payouts that belong to someone else.
- Script injection on minervachain.org or the bridge site that runs in another user's browser.
- A wallet bug that shows the wrong recipient, amount or network before the user approves.

### Minor: $1,000

Real security bugs with a limited effect.

- Making the bridge site, the rewards API or the wallet show wrong balances, fees or transfer status to other users.
- Getting a referral credited when the rules say it should not count.
- Crashing a single public service, such as the indexer or the rewards API, with a small number of requests.
- Leaking data that should be private, such as server-side configuration or another user's stored data.

A report must show a real effect on mainnet or on a released wallet to qualify. Best-practice advice with no attack behind it does not qualify. That includes missing headers, version banners, self-XSS, clickjacking on pages with no actions, and rate limits.

## In scope

**Chain (Minerva mainnet, chain 77139)**
- The node: minerva-geth, our CoreGeth fork, including the Minerva transaction type 0x4D, account control, key rotation and device keys.
- Precompiles `0x0000000000000000000000000000000000004D00` (ML-DSA-65 verify) and `0x0000000000000000000000000000000000004D01` (transaction context).
- System contracts `0x…0201` to `0x…0205` and the bridge contracts `0x…0301` (message registry), `0x…0302` (guardian verifier) and `0x…0303` (native bridge vault).

**Bridge contracts on Robinhood Chain (4663)**
- MRV token `0xBCc08d83dEFafd003ec20dBAB1De2bf9E9E5E880`
- Liquidity vault `0xA69b9c5c46431C746a0761c8D1F48452c39D999a`
- Deposit adapter `0xB0E7dF10A93F4cbb49AF21CD433cFF661A19cD9e`
- Message registry `0xd61cefD46eA650325Cf998387E8d7e9019d66106`
- Guardian manager `0xC318F1C206985393B8C348A67669d5c31c105ea0`
- Fee collector `0x17B1DE604709d4757fe4Bc66b01cC5293A6A731f`

**Services**
- The bridge relayer, guardians, indexer and monitor.
- The LP fee-share and referral payout service, and the rewards API at `mainnet.minervachain.org/bridge/api/rewards/`.

**Wallet**
- Minerva Wallet: the browser extension, desktop and mobile apps, current release only.
- The `@minervaquantum/sdk`, `@minervaquantum/pq-native-tx` and `@minervaquantum/chain-config` packages on npm.

**Websites**
- minervachain.org, mainnet.minervachain.org including /bridge, and the mainnet explorer, for bugs in our code or our configuration.

Source code: [github.com/MinervaQuantum](https://github.com/MinervaQuantum).

## Out of scope

- Robinhood Chain itself, Uniswap, Cloudflare, Blockscout and other third-party software. Report those to their owners.
- Moving the MRV market price with your own funds.
- Flooding services with traffic, spam, or attacks that need a large share of the network's hash power.
- Phishing, social engineering, and attacks on our staff, servers or accounts.
- Bugs that only exist on the testnet, in old wallet versions or in unreleased code.
- Bugs that need a compromised device, a malicious browser extension or physical access to the user's phone or computer.
- The known issues below.

## Known issues

These are known and do not qualify on their own:

- The contracts have not had an external audit.
- The bridge admin and guardian keys are online keys. Moving them offline is planned.
- The public Robinhood Chain RPC sometimes rate-limits the relayer, which can delay transfers.
- The bridge /admin page is a preview with no working actions.
- Node identity and peer-to-peer transport use classical cryptography.

## Rules

- **Never attack mainnet.** Prove the bug on the testnet (chain 77138, RPC `https://testnet.minervachain.org/rpc`, faucet at `https://testnet.minervachain.org/faucet`), on a local devnet, or on a local fork of Robinhood Chain, for example `anvil --fork-url https://rpc.mainnet.chain.robinhood.com`.
- **Do not touch funds that are not yours.** Do not read, change or delete other users' data beyond the minimum needed to show the bug.
- **Critical and Medium reports need a proof of concept**: a script, a test or exact steps we can run.
- **Keep it private until it is fixed.** Do not tell anyone else about the bug before we have fixed it and agreed a date with you.
- One report per bug. Explain the impact in your own words.

If you follow these rules, we treat your research as authorized and will not take legal action against you over it.

## How to report

Report privately on GitHub: [github.com/MinervaQuantum/minerva/security/advisories/new](https://github.com/MinervaQuantum/minerva/security/advisories/new). Use this for bugs in any part of the project. Never report a security bug in a public issue.

Include:
- what is affected, with the component, contract address or version;
- the steps or code to reproduce it;
- what an attacker gains;
- the address where you want to be paid.

## What happens next

| Step | When |
|---|---|
| We confirm we received your report | within 48 hours |
| We tell you the severity | within 7 days |
| We fix it | as fast as the fix allows, and we keep you updated |
| We pay you | within 14 days of the fix going live |

You can publish your findings 30 days after the fix, or earlier if we agree. With your permission, we credit you on this page.

We decide the final severity. If you disagree, tell us why and we will look again. We cannot pay anyone on a sanctions list, or anyone who broke these rules.

## Hall of fame

No reports yet. Be the first.
