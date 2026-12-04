# Troubleshooting

## "Could not sign — Failed to fetch" on the first send from a new mainnet account

Wallet versions before 0.3.2 tried to deploy an undeployed account through a faucet before sending, and the mainnet has no faucet. Update to 0.3.2 or later; counterfactual accounts now send directly. If you loaded the extension unpacked, reload the 0.3.2 folder in `chrome://extensions`.

## "Minerva Wallet only supports chain 0x12d52 in this build"

The extension before 0.3.1 was pinned to one network. Update; the header now has a network picker and dapps can request a switch. `0x12d52` is the testnet, `0x12d53` the mainnet.

## "Manifest file is missing or unreadable" when loading unpacked

You pointed Chrome at a folder that contains the zip or the extracted folder, not at the extracted folder itself. Choose the folder that directly contains `manifest.json`.

## Bridge deposit: "Interaction failed" in MetaMask

The transaction reverted on Robinhood Chain, most often with `AmountTooSmall` (selector `0xc2f5625a`): the amount after the 0.30 % fee was under 1 MRV. Send at least 1.00301 MRV. Only gas was spent. Current versions of the bridge page simulate the deposit first and block amounts that would revert.

## Bridge transfer stuck on "Waiting for the relayer"

* Check that the source transaction actually succeeded in the explorer of the source chain. The page marks reverted deposits as **Reverted**; older records of a failed deposit may still show as waiting.
* For amounts above 1,000 MRV the standard lane waits for Robinhood Chain's `finalized` tag, about 20 minutes, sometimes longer when the rollup's batch poster is slow. The Status tab shows the finalized block.
* Minerva → Robinhood: the Robinhood vault may not hold enough MRV. The health line shows available inventory. The transfer will expire and become refundable; see [Bridge MRV back to Robinhood Chain](bridge-to-robinhood.md).

## Balance shows 0 after bridging

Make sure the wallet is on the network you bridged to (header picker). Wait one Minerva block. Check the recipient address in the bridge's history against your Receive screen.

## "Undeployed" never changes

That is fine. An account stays counterfactual until something needs the contract (key rotation). Sending and receiving work either way.

## A dapp says my signature is invalid

Minerva signatures are ML-DSA-65, not ECDSA. The dapp must verify through the account's EIP-1271 method or with the public key. Point the developer to [Integrate a dapp](../build/dapp-integration.md).

## Transaction pending for a long time

Open it in Activity and use **Speed up**. If the network's block time is currently long (early mainnet with few miners), a pending transaction may simply be waiting for the next block; the explorer's home page shows the latest block and its age.

## I forgot my passcode

The wallet cannot recover it. Restore the account from a Recovery Kit exported earlier (it has its own passcode, the one used at export time). Without a kit, the funds are not recoverable.

## The explorer or Blockscout shows an error page

Two independent explorers exist for each network: `mainnet.minervachain.org/explorer` and `blockscout-mainnet.minervachain.org` (testnet: `testnet.minervachain.org/explorer` and `blockscout.minervachain.org`). If one is down, use the other, or query the RPC directly.

## Getting help

Open an issue in the matching repository under [github.com/MinervaQuantum](https://github.com/MinervaQuantum) with the wallet version (Settings page), the network, the transaction hash if any, and the exact message. Never include your Recovery Kit or passcode.
