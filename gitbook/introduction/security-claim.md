# The security claim

Minerva makes one precise security claim, and the documentation and the wallet are held to it:

> Breaking ECDSA/secp256k1 alone cannot move default Minerva Account funds or control protocol/admin accounts.

"Quantum-resistant" in these docs means resistant within this threat model, using the standardised post-quantum signature ML-DSA-65 (FIPS 204). It does not mean impossible to hack, and it does not mean every subsystem is post-quantum today.

## What is covered

* **Account funds.** A Minerva account executes and rotates its key only on an ML-DSA-65 signature verified by the node's precompile. There is no ECDSA owner, admin key or `onlyOwner` fallback.
* **The transaction path.** Native transactions are signed with ML-DSA-65 and the sender is derived from that signature. Legacy transaction types are rejected by consensus, so there is no EOA that could pay gas or relay on a user's behalf.
* **Replay.** The signed message binds the chain id, the account, the nonce, the target, the value and the calldata hash, so a signature cannot be reused on another account, chain or call.
* **Key rotation.** After a rotation the node rejects the rotated-out key at transaction admission and in block validation, not only in the contract.
* **Protocol roles.** The miner reward account, the bridge admin, the bridge relayer and the Minerva-side bridge guardians are all ML-DSA-65 accounts. No ECDSA key holds a privileged role on Minerva.
* **Releases.** Node and wallet releases are signed with an ML-DSA-65 signature over the checksum file, alongside a classical SSH signature.

## What is not covered

* **Proof of Work.** Reorgs and 51 % attacks are a consensus risk, separate from account security. Wait for confirmations in proportion to value; the bridge relayer waits 50 Minerva blocks before paying out a release.
* **The Robinhood Chain side of the bridge.** Robinhood Chain has no ML-DSA precompile, so its guardian manager verifies secp256k1 signatures. A break of secp256k1 could forge releases **out of the Robinhood vault**, never out of the Minerva vault. The Ethereum-side admin is a classical boundary.
* **Peer-to-peer transport.** Node identity and the RLPx handshake are still secp256k1 and ECDH. PQ signatures protect authorization; transport confidentiality is classical. A hybrid ML-KEM handshake is designed but not scheduled.
* **Your device.** If the ML-DSA private key leaks from a phone, a browser profile or a Recovery Kit, the attacker can sign. Rotate the key if you suspect this.
* **External review.** The node's precompile and signing path are covered by Go, Foundry and live network tests; an external audit is still open.

The detailed version, with the adversary model and the surface-by-surface coverage matrix, is in [Threat model](../protocol/threat-model.md).
