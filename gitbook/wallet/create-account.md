# Create an account

Creating a Minerva account generates an ML-DSA-65 key pair on your device and derives your `0x` address from it. Nothing is sent to the chain, nothing costs gas, and the address is usable immediately.

## Extension

1. Open the extension. Enter a passcode of at least 8 characters, twice.
2. Click **Create Minerva Account**.

![Create screen](../.gitbook/assets/ext-01-create.png)

The passcode encrypts the key at rest. The wallet cannot recover it: if you forget it, you need your Recovery Kit.

![Home after creation](../.gitbook/assets/ext-02-home.png)

The home card shows your balance, your address with a copy button, the latest block and the account's deployment state. The badge reads **PQ Native Pending Deployment** until the account contract exists on-chain; see below.

## Mobile and desktop

The onboarding walks through the same steps with more explanation.

| | |
|---|---|
| ![Welcome](../.gitbook/assets/mob-01-welcome.png) | ![Passcode](../.gitbook/assets/mob-02-passcode.png) |
| ![Your address](../.gitbook/assets/mob-03-address.png) | ![Summary](../.gitbook/assets/mob-04-summary.png) |

1. **Welcome.** Create a new account, or restore one from a Recovery Kit.
2. **Passcode.** At least 8 characters; on a phone, biometrics unlock the key afterwards.
3. **Your 0x address.** The address is shown with copy and share actions and a note that it is counterfactual.
4. **Summary.** The account label, its PQ Native validation, and a reminder to export a Recovery Kit before moving significant funds.

![Home on mobile](../.gitbook/assets/mob-05-home.png)

## Undeployed is normal

A new account is **counterfactual**: its address is reserved but no contract exists yet. It can receive MRV and tokens, and since wallet 0.3.2 it can send directly without being deployed first. The contract is deployed automatically the first time you need a feature that lives in it, such as key rotation, and the account pays for its own deployment. On the testnet the faucet deploys it for you.

## Where the address comes from

The address is `CREATE2(factory 0x…0203, salt 0, keccak256(creationCode ‖ yourPublicKey))`. The same key therefore yields the same address on the mainnet, the testnet and a devnet, and it stays the same through key rotations, because the chain tracks the current key in a registry rather than in the address.

## More accounts

**Manage accounts** in the account switcher creates further accounts (each a new key pair) or imports one from a Recovery Kit. Each account has its own address and its own kit.

## Next

* [Export a Recovery Kit](security-recovery.md) before you hold anything of value.
* [Bridge MRV to Minerva](bridge-to-minerva.md) to fund the account.
