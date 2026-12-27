# Local Labs

Labs are intended for isolated, local practice. They must not require access to real users, production services, or third-party infrastructure.

## Suggested exercises

1. **Access-control test harness:** create a tiny local API with two synthetic users and verify object ownership on every operation.
2. **State-machine testing:** model a simple escrow or withdrawal flow and write tests for invalid transitions.
3. **Signature domain exercise:** build a local example showing why chain ID, contract address, nonce, and domain separation matter.
4. **Solana account validation:** use a local validator to test signer, owner, and PDA constraints with generated keypairs.
5. **Mobile storage review:** inspect a demo app with synthetic tokens and compare insecure storage against platform-protected storage.

## Lab requirements

Run locally or in an explicitly controlled environment. Use generated keys, fake users, and synthetic assets. Do not expose a lab service to the public internet. Include setup, expected behavior, test cases, and cleanup steps. Keep vulnerable examples narrowly scoped and clearly labeled.

No lab in this repository grants permission to test a live target.
