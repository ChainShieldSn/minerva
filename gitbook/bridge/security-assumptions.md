# Security assumptions

* ERC-20 MRV already exists, is fixed supply and cannot be minted by the bridge. The bridge never introduces wrapped MRV.
* The Robinhood vault never releases more MRV than it holds; the Minerva vault never releases more than its reserve plus LP inventory.
* Releases are verified on-chain on **both** sides: full message, guardian threshold, unexpired deadline. A relayer can submit a release but cannot authorise one; the relayer key alone moves nothing.
* Cancellation needs evidence, never a timer. A lock or deposit is refundable only after guardians attest a cancellation, and guardians sign one only once the destination has recorded the message as Expired. Expired and Released are mutually exclusive on the destination regardless of clock skew.
* Executed transfers are settled on the source chain and can never be cancelled; cancelled transfers can never be confirmed.
* Deposits on Robinhood Chain are escrow until confirmed. Only settled deposits are swept into LP inventory.

## Guardians

* On Minerva, guardians sign with **ML-DSA-65**. A guardian is identified by the keccak256 of its 1,952-byte public key; an attestation is the signature over the 32-byte attested hash under the context `MINERVA_BRIDGE_GUARDIAN_V1`, verified through the node's precompile. With the native-transaction relayer envelope, no secp256k1 signature is involved in a release, settlement or cancellation on Minerva.
* On Robinhood Chain there is no ML-DSA precompile, so the guardian manager verifies secp256k1 signatures (threshold 2). This is a classical boundary: a break of secp256k1 could forge releases out of the Robinhood vault, never out of the Minerva vault.
* The Robinhood-side admin is the deployer key until the transfer to a multisig. A PQ-controlled Minerva account does not make a Robinhood Chain contract post-quantum.

## Finality and reorgs

* Minerva is treated as a sovereign Proof-of-Work chain. Unfinalised observations are not executable; reorged observations are invalidated and re-observed, never retried blindly.
* Robinhood Chain finality is the node's `finalized` tag, which Arbitrum Nitro advances only once the batch is posted to Ethereum and that Ethereum block is final. Sequencer confirmations are never trusted in the standard lane.
* Every release, fast lane or not, is preceded by a fresh read of the source receipt. A missing, reverted or moved transaction is never paid.
* The fast lane bounds reorg exposure by amount (1,000 MRV) and by total (5,000 MRV); the pool carries a loss below a paid fast release.

## Operations

The relayer is obliged to settle executed transfers on the source chain and to record expiries and cancellations. These steps are permissionless: anyone can perform them if the relayer does not. Pause controls exist on both vaults and the adapter; the Minerva-side pauser is the bridge admin account.
