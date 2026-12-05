# Addresses and constants

## Chains

| Network | Chain id | Hex | RPC |
|---|---|---|---|
| Minerva | 77139 | `0x12d53` | `https://mainnet.minervachain.org/rpc` |
| Minerva Testnet | 77138 | `0x12d52` | `https://testnet.minervachain.org/rpc` |
| Minerva Devnet | 77137 | `0x12d51` | `http://127.0.0.1:8545` |
| Robinhood Chain | 4663 | `0x1237` | public RPCs of the Robinhood Chain rollup |
| Robinhood Chain Testnet | 46630 | `0xb626` | |

## Genesis hashes

| Network | Hash |
|---|---|
| Minerva | `0xc6c1ed201cf79b13116217843a4711628f02d58bedfa4100a7fb3b4385f7dd07` |
| Minerva Testnet | `0x364c9c46ce915db7a4bbd746fabbab83a07ae3626773830090b4704a9799af38` |

## Protocol constants

| Constant | Value |
|---|---|
| Transaction type | `0x4D` (`MinervaPQTxV1`) |
| Transaction signing context | `MINERVA_PQ_TX_V1` |
| Account message context | `MINERVA_ACCOUNT_V1` |
| Bridge guardian context | `MINERVA_BRIDGE_GUARDIAN_V1` |
| Release signing context | `MINERVA_RELEASE_V1` |
| Bridge message domain | `keccak256("MINERVA_BRIDGE_MESSAGE_V1")` |
| Native MRV bridge asset id | `0xEeeeeEeeeEeEeeEeEeEeeEEEeeeeEeeeeeeeEEeE` |
| Signature scheme | ML-DSA-65 (FIPS 204): 1,952-byte public key, 3,309-byte signature |
| Reserved precompile range | `0x…4D00` to `0x…4DFF` |
| Native coin | MRV, 18 decimals |
| Block gas limit | 30,000,000 |
| Block reward | 1 MRV, halving every 10,500,000 blocks, zero from block 630,000,000 |
| Base fee split | 30 % miner, 70 % burned |

## Precompiles and system contracts (every Minerva network)

| Address | Name |
|---|---|
| `0x0000000000000000000000000000000000004D00` | ML-DSA-65 verifier |
| `0x0000000000000000000000000000000000004D01` | `MINERVA_TX_CONTEXT` |
| `0x0000000000000000000000000000000000004D02` | MHL-1 verifier (from the `minervaHashLadder` upgrade) |
| `0x0000000000000000000000000000000000000201` | `SecurityModeRegistry` |
| `0x0000000000000000000000000000000000000202` | `AccountReadinessRegistry` |
| `0x0000000000000000000000000000000000000203` | `MinervaAccountFactory` |
| `0x0000000000000000000000000000000000000204` | `AccountControlRegistry` |
| `0x0000000000000000000000000000000000000205` | `MinervaMigrationReserve` |
| `0x0000000000000000000000000000000000000206` | `MinervaHashLadderAccountFactory` (from the `minervaHashLadder` upgrade) |
| `0x0000000000000000000000000000000000000301` | `MinervaBridgeMessageRegistry` |
| `0x0000000000000000000000000000000000000302` | `MinervaPQGuardianVerifier` |
| `0x0000000000000000000000000000000000000303` | `MinervaNativeBridgeVault` |

## Mainnet accounts

| Role | Address |
|---|---|
| Miner reward account of the launch nodes | `0x8d9995f821f7EcA7FcE62bb81Ce20B84e4Ac5792` |
| Bridge admin, migration reserve controller | `0x1B8b01c78A71139A2796ce34a306304A58Cbc613` |
| Bridge relayer | `0x5D43f0D008fBcF441145aC547bc8b967247D2fC3` |

All three are ML-DSA-65 Minerva accounts.

## Robinhood Chain

| Contract | Address |
|---|---|
| MRV token | `0xBCc08d83dEFafd003ec20dBAB1De2bf9E9E5E880` |
| Deposit adapter | `0xB0E7dF10A93F4cbb49AF21CD433cFF661A19cD9e` |
| Liquidity vault | `0xA69b9c5c46431C746a0761c8D1F48452c39D999a` |
| Message registry | `0xd61cefD46eA650325Cf998387E8d7e9019d66106` |
| Guardian manager | `0xC318F1C206985393B8C348A67669d5c31c105ea0` |
| Fee collector | `0x17B1DE604709d4757fe4Bc66b01cC5293A6A731f` |
| Reward distributor | `0xCb5FBF52477dB34cF4744421717d7ea42B3f78eB` |

## Bootnodes

Mainnet: `enode://d2c423002b5fe7564791948210966b521434010ccf7041d31df0205ffe4a31223895974f1778ede6e742bea0ab4cb7f25f8833e2c7da5bde0d35d2ee0240aa17@40.160.80.95:30303` and `enode://78cf6e41f4c046cdbfce7b339f1ed4cbb54ff30660323e323fa12f9717bcd865aa4c5619aea0368e904e7b83e858c71f491eb6e1b0a3282a80d4ae0fb9ff0bd0@148.113.222.230:30303`.

Testnet: `enode://4137d64994dc7bc3d4cb86df2cfe7958ee8c55d004dc716594301b82b237734c0ed34a77853274884753f24bac653dec9232f01ad8789f14eaed8c826961fe16@148.113.213.71:30303`.
