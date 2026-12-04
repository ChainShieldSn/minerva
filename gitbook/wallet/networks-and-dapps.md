# Networks, dapps and the extension

## Switching networks

The extension's header has a network picker with **Minerva** (mainnet) and **Minerva Testnet**. Switching is immediate: balances, activity and the dapp provider all follow, and connected sites receive a `chainChanged` event. Your address is the same on both networks.

![The same account on the testnet](../.gitbook/assets/ext-08-testnet.png)

On mobile and desktop the network is under the **Chain** row of the account card. A dapp can also request a switch with `wallet_switchEthereumChain`; the wallet accepts either built-in network and refuses unknown chain ids.

## Connecting to a dapp

The extension injects a standard EIP-1193 provider and announces itself through EIP-6963, so a site's "connect wallet" button finds it like any other wallet. The first connection opens a prompt where you choose which account to share. **Connected apps** on the options page lists every site with access and lets you disconnect.

![Options page](../.gitbook/assets/ext-09-options.png)

## Reviewing a transaction

When a dapp asks you to send a transaction, the wallet opens a review window showing:

* the network and the account that will sign,
* the target contract and the value,
* the calldata, decoded when the method is known, and its hash,
* the gas estimate,
* the account's security mode.

Nothing is signed until you confirm. If the estimate fails because the call would revert, the review says so instead of letting you pay for a failing transaction.

## Signing messages

A dapp's `personal_sign` or typed-data request produces an ML-DSA-65 signature. Sites that verify signatures with ECDSA recovery will not accept it; Minerva-aware sites verify through the account's EIP-1271 method or with the public key. If a site shows "invalid signature" after you signed, that is why.

## The faucet button

On the **testnet**, **Faucet** requests 1 test MRV from the public faucet and deploys the account. On the mainnet there is no faucet, so the button has nothing to do; fund the account through the [bridge](bridge-to-minerva.md) or from another Minerva account.

## Developer mode

**Developer** on the options page shows the raw account state (deployment, key commitment, policy version), lets you set a custom RPC URL per network, and exposes the devnet (chain 77137) in development builds.

## Locking

**Lock** clears the decrypted key from memory. The wallet also locks itself after a period of inactivity; the passcode (or biometrics on a phone) unlocks it again.
