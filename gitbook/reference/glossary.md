# Glossary

**Account control registry.** The genesis contract at `0x…0204` that stores each account's current key commitment, algorithm and policy version. Consensus reads it to reject stale keys.

**Control key.** The ML-DSA-65 key that owns a Minerva account: it can spend without limits, rotate itself, and enrol or revoke device keys.

**Counterfactual account.** A Minerva account whose address exists (derived from its key) but whose contract has not been deployed. It can receive and spend; the wallet shows "Undeployed".

**Device key.** A secondary ML-DSA-65 key enrolled by the control key with a scope: allowed targets, a value limit, an expiry. Consensus restricts it to zero-value calls to the account itself; the account enforces the scope.

**EOA.** Externally owned account, an address controlled directly by an ECDSA private key. Minerva has none.

**Etherbase.** The address a miner's rewards are paid to. On Minerva it is a Minerva account; it needs no key on the mining host.

**Fast lane.** The bridge rule that releases transfers up to 1,000 MRV after one source block instead of waiting for full finality, with a 5,000 MRV cap on unfinalised fast releases.

**Guardian.** A key that attests bridge releases and cancellations. Minerva-side guardians are ML-DSA-65 (3 keys, threshold 2); Robinhood-side guardians are secp256k1.

**Ledger.** The on-chain accounting of a bridge vault: how much is LP inventory, protocol inventory, escrow or queued withdrawals, with invariants that always sum to the balance.

**MinervaPQTxV1.** The native transaction type, `0x4D`, signed with ML-DSA-65, whose sender is a Minerva account.

**ML-DSA-65.** Module-Lattice-Based Digital Signature Algorithm, security level 3, standardised in NIST FIPS 204. Minerva's account signature scheme.

**MRV.** The native coin of Minerva and the ERC-20 on Robinhood Chain that it redeems one for one.

**Policy version.** A counter in the account control record, 0 at creation, incremented by every rotation, enrolment or revocation. A transaction must carry the current value.

**PQ.** Post-quantum: cryptography designed to resist attacks by large quantum computers.

**PQ relayer.** The HTTPS gateway at `/pq-dev/send-raw` that forwards wallet-signed raw transactions to a node. It holds no key.

**Protocol inventory.** The part of a bridge vault's balance owned by the protocol rather than by liquidity providers; on Minerva, the bridge reserve.

**Recovery Kit.** Minerva Wallet's encrypted export of an account's key material, restorable on another device with the same passcode.

**Security mode.** The label an account records about its own posture (`PQ Native` for default Minerva accounts).

**System contracts.** The contracts installed at genesis at fixed addresses (`0x…0201` to `0x…0205`, bridge `0x…0301` to `0x…0303`).
