# Referrals

Anyone can earn part of the bridge fee by referring people to the bridge. Referrers receive **10 % of the bridge fee** of every completed transfer made through their link, in either direction, paid weekly in MRV on Robinhood Chain. The person bridging pays the same fee: the referral share comes from the bridge's own funds, on top of the 50 % that goes to [liquidity providers](liquidity-providers.md).

## Get a link

Open [mainnet.minervachain.org/bridge/refer](https://mainnet.minervachain.org/bridge/refer) and enter, or connect, an address you control on Robinhood Chain. Your link is:

```text
https://mainnet.minervachain.org/bridge/?ref=<your Robinhood Chain address>
```

Payouts go to that address on Robinhood Chain. Do not use a Minerva account address: it cannot sign on Robinhood Chain. The Minerva Wallet's **Earn** tab shows the same link and your earnings.

## How a referral is recorded

* A browser that opens a referral link remembers it for 60 days; the latest link opened is the one that counts.
* When a transfer starts, the bridge page appends 24 bytes to the call data of `bridgeToMinerva` (Robinhood Chain) or `lockNativeMRVTo` (Minerva): the referrer's 20-byte address followed by the tag `6d727672` ("mrvr"). The contracts ignore trailing call data. The referral is therefore on-chain, and only the sender of a transfer can attach one.
* The page shows "Referred by …" above the button, with a Remove link.
* Wallets and apps that build bridge transactions themselves can append the same 24 bytes.

## Payouts

* Every Thursday at 00:00 UTC the fee-share payer sends each referrer 10 % of the fees of their referred, completed transfers since the last payout.
* Amounts under 0.1 MRV wait until they add up.
* Transfers sent by the referrer, or to the referrer's own address, do not count. Neither do the bridge's own contracts.
* Each transfer is paid at most once. The program counts transfers from 7 December 2026.

Earnings per address are public at `https://mainnet.minervachain.org/bridge/api/rewards/referrals/<address>`, and totals on the [stats page](https://mainnet.minervachain.org/bridge/stats).
