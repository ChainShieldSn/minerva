# Bridge MRV to Minerva

Move ERC-20 MRV from Robinhood Chain into native MRV on Minerva. You pay once on Robinhood Chain; the release on Minerva needs nothing from you.

## Before you start

* ERC-20 MRV in a Robinhood Chain wallet (MetaMask, Rabby, any EVM wallet) and a little ETH there for gas.
* Your Minerva address, from Minerva Wallet. The bridge fills it in automatically when the extension is installed.
* Send at least **1.00301 MRV**; after the 0.30 % fee the net amount must be 1 MRV or more. Up to 1,000 MRV arrives in about 15 seconds; larger amounts wait for Robinhood Chain finality, about 20 minutes.

## Steps

1. Open [mainnet.minervachain.org/bridge](https://mainnet.minervachain.org/bridge). The direction defaults to Robinhood Chain → Minerva.

   ![Bridge, Robinhood Chain to Minerva](../.gitbook/assets/bridge-mainnet.png)

2. Click **Connect a Robinhood Chain wallet** and approve the connection in your EVM wallet. The page switches it to Robinhood Chain (chain id 4663) if needed.
3. Check the **To** row. With Minerva Wallet installed the recipient is your Minerva address and the row shows its current balance on Minerva. **Change** lets you paste any other Minerva address.
4. Enter the amount. The card shows the fee, the time to receive and which lane applies.
5. Click the send button. Your EVM wallet asks for two confirmations the first time: an ERC-20 approval for the deposit adapter, then the deposit itself. The page simulates the deposit first and refuses to submit one that would revert.
6. Watch the status: **Deposited** once the Robinhood transaction is mined, **Waiting for finality** or **Waiting for the relayer** while guardians attest, **Released** when the MRV is on Minerva. The Transfers tab and the history drawer keep the record.

Open Minerva Wallet: the balance has increased by the net amount. The account does not need to be deployed to receive.

## What the statuses mean

| Status | Meaning |
|---|---|
| Deposited | your ERC-20 MRV is in escrow on Robinhood Chain and the message exists |
| Waiting for finality | the amount is above the fast lane, or the fast-lane exposure is used; the relayer waits for Robinhood's finalized tag |
| Waiting for the relayer | the relayer is collecting the 2-of-3 guardian attestations and submitting the release |
| Released | native MRV has been paid to the recipient on Minerva |
| Reverted | the Robinhood transaction failed (for example amount under the minimum); nothing left your wallet except gas |
| Expired / Refundable | the release could not happen before the deadline; after guardians attest the cancellation you can reclaim the escrow |

## If something goes wrong

* **"Interaction failed" in MetaMask, nothing on Minerva.** The deposit reverted. The usual cause was an amount whose net value fell under 1 MRV; the page now blocks this. Nothing was taken.
* **Stuck on "Waiting for the relayer" for more than a few minutes.** Check the Status tab: if the Robinhood `finalized` block is far behind the head, the chain's batch poster is slow and the standard lane waits with it. Fast-lane transfers do not depend on it.
* **The recipient shows the wrong address.** Click **Change** and paste the address from Minerva Wallet's Receive screen. Funds sent to an address you do not control cannot be recovered.

See [Troubleshooting](troubleshooting.md) for more.
