# Contract addresses

## Robinhood Chain (chain id 4663)

| Contract | Address |
|---|---|
| MRV token (ERC-20) | `0xBCc08d83dEFafd003ec20dBAB1De2bf9E9E5E880` |
| Deposit adapter (`MRVBridgeDepositAdapter`) | `0xB0E7dF10A93F4cbb49AF21CD433cFF661A19cD9e` |
| Liquidity vault (`MRVBridgeLiquidityVault`) | `0xA69b9c5c46431C746a0761c8D1F48452c39D999a` |
| Message registry | `0xd61cefD46eA650325Cf998387E8d7e9019d66106` |
| Guardian manager | `0xC318F1C206985393B8C348A67669d5c31c105ea0` |
| Fee collector | `0x17B1DE604709d4757fe4Bc66b01cC5293A6A731f` |
| Reward distributor | `0xCb5FBF52477dB34cF4744421717d7ea42B3f78eB` |

Deployed 2026-12-03, sources verified on Sourcify (exact match) and visible on [robinhoodchain.blockscout.com](https://robinhoodchain.blockscout.com). Deposits opened 2026-12-04. Withdrawal cooldown and reward epoch length are both 7 days.

## Minerva mainnet (chain id 77139)

| Contract | Address |
|---|---|
| `MinervaBridgeMessageRegistry` | `0x0000000000000000000000000000000000000301` |
| `MinervaPQGuardianVerifier` (ML-DSA-65, 2 of 3) | `0x0000000000000000000000000000000000000302` |
| `MinervaNativeBridgeVault` | `0x0000000000000000000000000000000000000303` |
| Bridge admin (Minerva account) | `0x1B8b01c78A71139A2796ce34a306304A58Cbc613` |
| Bridge relayer (Minerva account, `RELAYER_ROLE`) | `0x5D43f0D008fBcF441145aC547bc8b967247D2fC3` |

The Minerva-side contracts were installed at genesis; the vault's remote chain registry maps chain 4663 to the MRV token above. The guardian key hashes are `0x2b11ea29…80ce`, `0x372ba034…52d7` and `0x13a25acb…3c46`.

## Testnet pair

| Chain | Contract | Address |
|---|---|---|
| Minerva testnet (77138) | native vault | `0x3Fb3777e302e2d9bfea2C70F7BC70fC43ee8682b` |
| Robinhood Chain Testnet (46630) | liquidity vault | `0xd61cefD46eA650325Cf998387E8d7e9019d66106` |
| Robinhood Chain Testnet (46630) | deposit adapter | `0xA0062579a7Ad9029714821570b317399BcC4beC9` |
| Robinhood Chain Testnet (46630) | test MRV token | `0xCb5FBF52477dB34cF4744421717d7ea42B3f78eB` |

The testnet uses a separate test token with no value. Records for every deployment are in `bridge/deployments/` in the bridge repository.
