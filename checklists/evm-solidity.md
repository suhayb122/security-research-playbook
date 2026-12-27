# EVM and Solidity Checklist

Review source code and local test environments first. Interact with deployed contracts only when the program explicitly permits the exact network and test method.

## Architecture and trust

- [ ] Map contracts, proxies, implementations, libraries, and dependencies.
- [ ] Identify privileged roles, ownership transfer, pause controls, and upgrade paths.
- [ ] Trace asset custody, accounting variables, and token flows.
- [ ] Identify oracle, bridge, relayer, and callback assumptions.

## Access control

- [ ] Verify authorization on every privileged state transition.
- [ ] Review initialization and re-initialization protections.
- [ ] Check role administration and role-grant boundaries.
- [ ] Review proxy storage layout and upgrade authorization.

## State and accounting

- [ ] Define balance, supply, debt, share, and collateral invariants.
- [ ] Check rounding direction and precision across conversions.
- [ ] Review fee calculations, caps, and boundary values.
- [ ] Check state updates around external calls and callbacks.
- [ ] Review reentrancy assumptions, including cross-function paths.

## External dependencies

- [ ] Validate oracle freshness, decimals, bounds, and failure behavior.
- [ ] Check token assumptions, including non-standard return behavior.
- [ ] Review flash-loan and callback trust boundaries.
- [ ] Check chain ID, domain separator, nonce, and signature validation.

## Testing

- [ ] Write unit tests for security invariants.
- [ ] Use fuzzing or property-based tests locally.
- [ ] Add regression tests for confirmed issues.
- [ ] Review compiler version, optimizer settings, and dependency versions.
- [ ] Do not test mainnet or public testnets unless expressly authorized.
