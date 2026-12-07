# Bridge MRV back to Robinhood Chain

Move native MRV from Minerva into ERC-20 MRV on Robinhood Chain. You sign one lock transaction with Minerva Wallet; the release on Robinhood Chain is paid by the relayer out of liquidity-provider inventory.

## Before you start

* MRV in your Minerva account, plus a little extra for gas.
* A Robinhood Chain address to receive the ERC-20 MRV.
* **Check liquidity.** The Robinhood vault pays out of inventory deposited by liquidity providers. The bridge's health line shows the available amount; a lock larger than that cannot be released and will go through expiry and refund instead. The reserve on the Minerva side does not help in this direction.
* Minimum 1.00301 MRV. Every transfer in this direction waits 360 Minerva blocks, about an hour. Mining on mainnet is concentrated: one address produces most blocks; see [How the bridge works](../bridge/how-it-works.md#finality).

## Steps

1. Open [mainnet.minervachain.org/bridge](https://mainnet.minervachain.org/bridge) and flip the direction to Minerva → Robinhood Chain with the arrow button.
2. **Connect wallet** in the header and choose Minerva Wallet. The extension asks which account to connect. If it is on the testnet, the page asks it to switch to the mainnet.
3. The **To** row shows your connected EVM address on Robinhood Chain and its MRV balance there. **Change** lets you enter any other Robinhood address.
4. Enter the amount and click the send button. Minerva Wallet opens its review window with the vault address `0x…0303`, the amount and the calldata hash.
5. Confirm. The wallet signs the lock as a native transaction and submits it. A counterfactual account signs directly; no deployment step.
6. Watch the status: **Locked** once the Minerva transaction is mined, then **Waiting for the relayer**, then **Released** when the ERC-20 MRV is in your Robinhood wallet. Add the MRV token (`0xBCc08d83dEFafd003ec20dBAB1De2bf9E9E5E880`) to that wallet to see it.

## Fees and timing

0.30 % of the amount is deducted; the Minerva gas for the lock is paid by your account; the Robinhood gas for the release is paid by the relayer. Transfers take 360 Minerva blocks plus a Robinhood block, about an hour.

## If the vault cannot pay

A lock whose net amount exceeds the Robinhood vault's inventory stays unreleased until the deadline passes. Anyone can then record it as expired on Robinhood Chain; guardians attest the cancellation; your lock becomes refundable from the Minerva vault, minus nothing but the gas you already paid. The bridge's Transfers tab shows a **Refund** action when that point is reached. No timer refunds on its own, so this takes at least the deadline plus 15 minutes.

Liquidity providers can add inventory at any time through the Liquidity tab; see [Liquidity providers](../bridge/liquidity-providers.md).
