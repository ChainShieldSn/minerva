# Verify a release

Every Minerva artifact, node or wallet, ships with a `SHA256SUMS` file and two signatures over it: a classical SSH signature and an **ML-DSA-65** signature (`SHA256SUMS.mldsa65.json`, context `MINERVA_RELEASE_V1`). A release is valid only when the checksums match and the signature you check verifies against the published public key.

## Wallet downloads

Downloads live at `https://testnet.minervachain.org/downloads/<version>/` (the mainnet wallet is served from this host too); `https://testnet.minervachain.org/downloads/latest.json` names the current version and lists every file with its SHA-256.

```sh
V=0.3.2
BASE=https://testnet.minervachain.org/downloads/$V
curl -fsSLO $BASE/minerva-wallet-extension-$V-chrome-mv3.zip
curl -fsSLO $BASE/SHA256SUMS
curl -fsSLO $BASE/SHA256SUMS.mldsa65.json
curl -fsSLO $BASE/wallet-release.pub

sha256sum -c SHA256SUMS --ignore-missing
# minerva-wallet-extension-0.3.2-chrome-mv3.zip: OK
```

Verify the ML-DSA-65 signature with the network repository's release tool (no node or build needed, only the package):

```sh
git clone https://github.com/MinervaQuantum/minerva-network network && cd network && pnpm install
pnpm --filter @minervaquantum/pq-native-tx release:pq verify \
  /path/to/wallet-release.pub /path/to/SHA256SUMS /path/to/SHA256SUMS.mldsa65.json
```

The verifier trusts only the public key you pass and fails on any byte change of `SHA256SUMS`. Pin `wallet-release.pub` the first time you download it and compare on later releases; the key is also published on the website's wallet page.

## Node builds

Node binaries are built from source today with `docker build -f infra/Dockerfile.node` or `pnpm coregeth:build`. The build is reproducible: `GOFLAGS=-trimpath -buildvcs=false`, `-ldflags "-buildid="`, pinned Go 1.22.12, no local paths in cgo objects, deterministic tarballs. Two builds of the same commit are byte-identical, which you can check yourself:

```sh
pnpm release:check-reproducible      # builds twice and compares SHA-256 of binary and archive
```

When a tagged node release is published, it carries the same `SHA256SUMS` with both signatures plus the genesis hashes per profile and the system-contract code hashes. Verify with:

```sh
MINERVA_RELEASE_PQ_PUBLIC_KEY_FILE=release.pub pnpm release:verify <release-dir>
# or the SSH signature:
bash scripts/release/verify-release.sh <release-dir> allowed_signers
```

where `allowed_signers` is the maintainers' key list in the format `release@minerva namespaces="minerva-release" ssh-ed25519 AAAA…`.

## Container images

Reference images by digest (`image@sha256:…`), never by a mutable tag, once published images exist. Until then, build locally; the Dockerfile mirrors the release build so the binary inside matches the published checksums for the same commit.

## Genesis

The genesis hash is part of every release note and is pinned by the node image. `minerva-geth genesis-hash genesis.json` computes it offline; `minerva-geth doctor --genesis genesis.json` checks it against a running node.
