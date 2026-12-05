# Check it yourself

The bridge reserve, the MRV supply and the post-quantum verifier live on public chains. These are the exact calls, the answers to expect, and what those answers do and do not prove. The website page at [minervachain.org/verify](https://minervachain.org/verify/) runs the same calls from your browser.

## 1. The bridge reserve

MRV exists as a fixed-supply ERC-20 on Robinhood Chain and as the native coin of Minerva. At Minerva genesis the native bridge vault was given the same amount as the ERC-20 supply. Every deposit on Robinhood Chain releases native MRV from that vault; every lock of native MRV releases ERC-20 from the Robinhood Chain liquidity vault. Nothing mints. So the ERC-20 total supply minus the native vault balance is the native MRV released so far, and the Robinhood Chain vault holds the matching ERC-20 deposits.

```sh
# 1. Native MRV held by the bridge vault on Minerva mainnet (wei, hex)
curl -s -X POST -H 'content-type: application/json' https://mainnet.minervachain.org/rpc \
  --data '{"jsonrpc":"2.0","id":1,"method":"eth_getBalance","params":["0x0000000000000000000000000000000000000303","latest"]}'

# 2. The vault is a contract: 14,075 bytes of code at the same address
curl -s -X POST -H 'content-type: application/json' https://mainnet.minervachain.org/rpc \
  --data '{"jsonrpc":"2.0","id":1,"method":"eth_getCode","params":["0x0000000000000000000000000000000000000303","latest"]}' | wc -c

# 3. Fixed ERC-20 supply on Robinhood Chain (totalSupply())
curl -s -X POST -H 'content-type: application/json' https://rpc.mainnet.chain.robinhood.com \
  --data '{"jsonrpc":"2.0","id":1,"method":"eth_call","params":[{"to":"0xBCc08d83dEFafd003ec20dBAB1De2bf9E9E5E880","data":"0x18160ddd"},"latest"]}'

# 4. ERC-20 MRV held by the Robinhood Chain liquidity vault (balanceOf(vault))
curl -s -X POST -H 'content-type: application/json' https://rpc.mainnet.chain.robinhood.com \
  --data '{"jsonrpc":"2.0","id":1,"method":"eth_call","params":[{"to":"0xBCc08d83dEFafd003ec20dBAB1De2bf9E9E5E880","data":"0x70a08231000000000000000000000000a69b9c5c46431c746a0761c8d1f48452c39d999a"},"latest"]}'

# hex wei to MRV
python3 -c 'print(int("0x3365575c9b9ca7b44320f16",16)/1e18)'
```

Read on 2026-12-05 (the first four move with every bridge transfer):

| Reading | Value |
|---|---|
| Native vault balance (Minerva) | 994,140,597.68 MRV |
| Code at the vault address | 14,075 bytes |
| ERC-20 total supply (Robinhood Chain) | 994,141,665.19 MRV |
| Liquidity vault ERC-20 balance (Robinhood Chain) | 1,070.61 MRV |
| Native MRV released so far (supply minus vault) | 1,067.51 MRV |

**A common misread.** The Robinhood Chain vault holds ERC-20 MRV, not the chain's native coin. `eth_getBalance` on it returns zero ETH and says nothing about MRV; use `balanceOf` on the token contract, as in call 4. On Minerva, MRV is the native coin, so `eth_getBalance` on the vault is the right call, as in call 1.

Independent views: the vault on [Blockscout for Minerva mainnet](https://blockscout-mainnet.minervachain.org/address/0x0000000000000000000000000000000000000303), on the [Minerva explorer](https://mainnet.minervachain.org/explorer/address/0x0000000000000000000000000000000000000303), and the [liquidity vault on Robinhood Chain Blockscout](https://robinhoodchain.blockscout.com/address/0xA69b9c5c46431C746a0761c8D1F48452c39D999a).

## 2. The ML-DSA-65 verifier

The verifier at `0x…4D00` is a precompile: it is implemented inside the node, like `ecrecover` at `0x…01` on Ethereum. A precompile address has no bytecode, so `eth_getCode` returns `0x`. That is the design, not a missing deployment. The test that matters is behaviour.

```sh
# Valid ML-DSA-65 signature: the precompile returns true (…01)
curl -s https://minervachain.org/verify/mldsa65-call.json | curl -s -X POST -H 'content-type: application/json' --data @- https://mainnet.minervachain.org/rpc

# Same signature over a message with one letter changed: returns false (…00)
curl -s https://minervachain.org/verify/mldsa65-call-tampered.json | curl -s -X POST -H 'content-type: application/json' --data @- https://mainnet.minervachain.org/rpc

# No bytecode at a precompile address is normal
curl -s -X POST -H 'content-type: application/json' https://mainnet.minervachain.org/rpc \
  --data '{"jsonrpc":"2.0","id":1,"method":"eth_getCode","params":["0x0000000000000000000000000000000000004D00","latest"]}'
```

The signed vector is public and reproducible: [mldsa65-vector.json](https://minervachain.org/verify/mldsa65-vector.json) holds the key, message, context and signature. The key comes from a public seed and holds nothing. It is signed deterministically so it reproduces byte for byte; wallets sign hedged, with fresh randomness each time. Regenerate it with the SDK:

```ts
import { generateMLDSA65KeyPair, signMLDSA65 } from "@minervaquantum/pq-native-tx";
import { encodeAbiParameters, stringToHex, keccak256 } from "viem";

const kp = generateMLDSA65KeyPair(keccak256(stringToHex("minervachain.org verify-it-yourself 2026-12-05")));
const message = stringToHex("Minerva mainnet 77139: anyone can check this signature");
const signature = signMLDSA65(message, kp.privateKey, { context: "MINERVA_DOCS_DEMO", deterministic: true });
const data = encodeAbiParameters(
  [{ type: "bytes" }, { type: "bytes" }, { type: "bytes" }, { type: "bytes" }],
  [kp.publicKey, message, stringToHex("MINERVA_DOCS_DEMO"), signature],
);
// eth_call { to: "0x0000000000000000000000000000000000004D00", data } on any Minerva RPC returns 0x…01
```

The precompile has been active since block 0 on mainnet and testnet. Separately, every transaction on Minerva mainnet is type `0x4D` and carries an ML-DSA-65 signature that consensus checks before the block is valid; open any transaction in the [explorer](https://mainnet.minervachain.org/explorer/txs). The ABI and gas are in [Precompiles and system contracts](../protocol/system-contracts.md).

## What these calls do not prove

* No independent review or audit of the vault, the bridge or the node has taken place. A balance proves inventory, not code correctness.
* The Robinhood Chain side of the bridge is controlled by classical secp256k1 guardian keys and a single admin key today; bridged funds there sit outside the post-quantum claim.
* The reserve backs ERC-20 MRV one for one by construction. It says nothing about price, markets or liquidity on any venue.
* The figures move with every transfer. Read them again rather than quoting this page.
