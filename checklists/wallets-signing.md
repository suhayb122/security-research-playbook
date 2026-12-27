# Wallets and Signing Checklist

Assess wallet and signing flows only within the authorized application and test environment.

## Transaction intent

- [ ] Verify chain ID, network, destination, value, and calldata are bound to user intent.
- [ ] Check that displayed transaction details match the bytes actually signed.
- [ ] Review token approvals, allowance scope, and revocation UX.
- [ ] Check nonce handling and replay protections.
- [ ] Review typed-data domain separation and signature expiry.

## Account and key boundaries

- [ ] Confirm private keys and seed phrases remain within the intended secure boundary.
- [ ] Check clipboard, logs, crash reports, analytics, and backup paths for secret exposure.
- [ ] Review account import, export, recovery, and device migration.
- [ ] Check lock state, biometric fallback, and session lifetime.

## Network and dApp interaction

- [ ] Review chain switching and network mismatch handling.
- [ ] Validate origin and dApp connection permissions.
- [ ] Check session revocation and account disconnect behavior.
- [ ] Review deep links and universal links for parameter tampering.
- [ ] Check signing prompts for blind-signing and misleading metadata risks.

## Evidence

- [ ] Use test wallets with no real funds.
- [ ] Never share seed phrases, private keys, or live authorization signatures.
- [ ] Redact addresses if they identify private users or confidential program activity.
