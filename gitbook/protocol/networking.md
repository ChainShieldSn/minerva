# Networking

Minerva nodes speak the standard Ethereum devp2p stack: discovery over UDP 30303, RLPx over TCP 30303, and the `eth/68` wire protocol. Any firewall rule that works for a go-ethereum node works here.

## What is post-quantum and what is not

| Surface | Today | Plan |
|---|---|---|
| Transaction authorization | ML-DSA-65 | done |
| Node identity (enode id) | secp256k1 node key | ML-DSA-65 node certificate bound to the enode id, exchanged in the RLPx `hello`, designed but not scheduled |
| Transport key agreement | ECDH over secp256k1 | hybrid ML-KEM-768 + ECDH handshake, a protocol change for every client, not scheduled before the account layer has shipped broadly |

The honest statement of the security claim is therefore: PQ signatures protect authorization, Proof of Work protects ordering, and transport confidentiality is classical. A passive adversary with a quantum computer could read gossip traffic; it could not forge a transaction or a block reward.

## Bootnodes

Each network publishes its bootnodes in a signed-off manifest next to the genesis: `https://mainnet.minervachain.org/bootnodes.json` and `https://testnet.minervachain.org/bootnodes.json`. The manifest carries the network name, chain id, genesis hash and enodes, so a node operator can check all three against the node's own `genesis-hash` output before connecting.

## Genesis pinning

The node image refuses to start if the genesis file's hash differs from the pinned `MINERVA_GENESIS_HASH`, and `minerva-geth doctor --genesis` verifies the hash of a running node. A peer on a different genesis is simply never useful: it fails the handshake on the genesis hash.

## Public RPC

The public RPC endpoints sit behind nginx with TLS and per-IP rate limits (20 requests per second on the mainnet and testnet RPC, burst 40). They are a convenience for wallets and explorers, not a dependency: anyone can run a node and point the SDK or the wallet's custom-RPC setting at it. The node's own RPC listens on `127.0.0.1:8545` by default and should be fronted by a reverse proxy before it is exposed.
