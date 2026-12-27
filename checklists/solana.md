# Solana Program Checklist

Prefer local validators and controlled accounts. Follow explicit network restrictions.

## Accounts and ownership

- [ ] Verify account ownership before trusting account data.
- [ ] Check account relationships and expected account types.
- [ ] Validate PDA seeds, bump handling, and derivation constraints.
- [ ] Ensure writable and signer privileges are no broader than required.
- [ ] Check duplicate or aliased account handling.

## Authorization

- [ ] Verify signer requirements for every privileged instruction.
- [ ] Check authority fields against the expected signer.
- [ ] Review initialization, close, and authority-transfer paths.
- [ ] Ensure client-provided account addresses cannot bypass ownership rules.

## State and arithmetic

- [ ] Validate instruction arguments and account state.
- [ ] Check integer overflow, underflow, precision, and rounding.
- [ ] Review rent, lamport, token, and accounting invariants.
- [ ] Check replay, lifecycle, and state-transition constraints.

## Cross-program interactions

- [ ] Review CPI targets and expected program IDs.
- [ ] Validate data and signer assumptions across CPI boundaries.
- [ ] Check token program variants and account extensions.
- [ ] Review return-data assumptions and error handling.

## Testing

- [ ] Build local tests for each security invariant.
- [ ] Use synthetic keypairs and local fixtures.
- [ ] Add regression tests for confirmed issues.
- [ ] Avoid real-user accounts, mainnet, or public testnets unless expressly permitted.
