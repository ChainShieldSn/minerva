# Send and receive MRV

## Receive

Tap **Receive** to show your address as text and as a QR code. Share either. The same address receives MRV, ERC-20 tokens and NFTs on Minerva, and it is valid on both the mainnet and the testnet.

![Receive](../.gitbook/assets/ext-03-receive.png)

Incoming MRV appears in the balance after one block. A counterfactual account receives exactly like a deployed one.

## Send

Tap **Send**, choose the asset (MRV or any tracked token), paste the recipient's `0x` address, enter the amount, and press **Sign & send**.

![Send](../.gitbook/assets/ext-04-send.png)

What happens:

1. The wallet estimates gas from the network and builds a `MinervaPQTxV1`.
2. Your ML-DSA-65 key signs it locally; the passcode never leaves memory.
3. The signed transaction is submitted through the network's PQ relayer, or directly to the RPC.
4. The transaction appears under **Activity** as pending, then as confirmed with a link to the explorer.

Gas is paid in MRV from the sending account. A simple transfer costs a few hundred thousand gas because the transaction carries the full post-quantum signature; at the current base fee that is a tiny fraction of an MRV.

## Tokens

**Manage tokens** adds an ERC-20 by address or discovers tokens the indexer has seen for your account. Token sends are ordinary contract calls (`transfer`) executed by your account and go through the same signing flow.

## Speed up and cancel

A pending transaction can be resent with a higher fee (**Speed up**) or replaced with a zero-value self-transfer (**Cancel**) from its Activity entry, as long as it has not been mined.

## Activity

**Activity** lists sends, receives, deployments, key rotations and dapp transactions with their status and hash. Tap an entry to open it in the explorer at `mainnet.minervachain.org/explorer`.

![The explorer](../.gitbook/assets/explorer-mainnet.png)

## Minimums and limits

There is no minimum for a plain transfer. For bridge transfers the minimum is 1.00301 MRV; see [Bridge MRV back to Robinhood Chain](bridge-to-robinhood.md).
