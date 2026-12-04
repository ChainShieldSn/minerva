# Install Minerva Wallet

Minerva Wallet is the reference wallet for Minerva accounts. One ML-DSA-65 key, one `0x` address, the same on the mainnet and the testnet. It comes as a browser extension, a mobile app and a desktop app that share the same code for keys, signing and the Minerva RPC client.

| Platform | Get it | Key storage |
|---|---|---|
| Chrome, Brave, Edge | [Chrome Web Store](https://chromewebstore.google.com/detail/minerva-wallet/iegidkffkmhmbmdhckcgdcphjkakjjno), or the unpacked zip from the downloads page | encrypted blob in extension storage, unlocked in memory only |
| Firefox | `minerva-wallet-extension-<version>-firefox-mv3.zip` from the downloads page | same |
| Android | `minerva-wallet-<version>-android.apk` from the downloads page | Android Keystore, biometric unlock |
| iOS | not yet published | |
| Linux | `.AppImage` or `.deb` from the downloads page | Secret Service (libsecret) |
| macOS, Windows | installers attached to tagged releases on [GitHub](https://github.com/MinervaQuantum/minerva-wallet/releases) | Keychain / Credential Manager |

The current version is **0.3.2**. All files, checksums and the release signature are at [testnet.minervachain.org/downloads/0.3.2/](https://testnet.minervachain.org/downloads/0.3.2/); `downloads/latest.json` always names the newest version.

## Browser extension

From the store: install, pin the Minerva icon, click it. You land on the create screen.

![The extension on first open](../.gitbook/assets/ext-01-create.png)

From the zip (Chrome and Chromium browsers): download `minerva-wallet-extension-0.3.2-chrome-mv3.zip`, unzip it **into its own folder**, open `chrome://extensions`, switch on Developer mode, click **Load unpacked** and choose that folder (the one that contains `manifest.json`, not the Downloads folder itself). Firefox: `about:debugging#/runtime/this-firefox`, **Load Temporary Add-on**, pick the zip.

A wallet loaded unpacked has a different extension id from the store install, and therefore its own vault. If you later switch to the store version, restore your account there from its Recovery Kit.

## Android

Download the APK, allow installation from your browser when Android asks, and open it. The app requires a device lock and uses biometrics to unlock the signing key.

## Linux desktop

```sh
V=0.3.2
curl -fsSLO https://testnet.minervachain.org/downloads/$V/minerva-wallet-$V-linux-x86_64.AppImage
chmod +x minerva-wallet-$V-linux-x86_64.AppImage
./minerva-wallet-$V-linux-x86_64.AppImage
# or
sudo apt install ./minerva-wallet-$V-linux-x86_64.deb
```

Ubuntu 22.04 and 24.04 are supported (Tauri needs `webkit2gtk-4.1`). macOS and Windows builds are unsigned today, so Gatekeeper and SmartScreen warn on first launch.

## Verify what you downloaded

Every release ships `SHA256SUMS`, an ML-DSA-65 signature over it (`SHA256SUMS.mldsa65.json`) and the release public key (`wallet-release.pub`).

```sh
cd ~/Downloads
curl -fsSLO https://testnet.minervachain.org/downloads/0.3.2/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing
# minerva-wallet-extension-0.3.2-chrome-mv3.zip: OK
```

To check the post-quantum signature as well, see [Verify a release](../node/verify-release.md).

## Networks in the wallet

The wallet starts on the **Minerva** mainnet. The **Minerva Testnet** is built in and selectable from the network picker; your address is the same on both. The mainnet has no faucet; the testnet faucet pays 1 test MRV per request.

## Privacy

Keys never leave the device. The wallet talks to the network's public RPC, relayer and indexer, and to nothing else; there are no analytics. The full policy is at [minervachain.org/privacy](https://minervachain.org/privacy/).
