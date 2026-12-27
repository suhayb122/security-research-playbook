# Rules of Engagement

Authorization is a prerequisite, not an assumption inferred from a public deployment, a bug bounty listing, or the ability to reach a system.

## Pre-engagement gate

Verify and record:

- The program owner and source of authorization.
- Exact in-scope domains, applications, repositories, contracts, chains, and accounts.
- Explicit exclusions, including third-party services and dependencies.
- Permitted test types and prohibited techniques.
- Rate limits, testing windows, and required identification headers.
- Rules for test accounts, data handling, proof-of-concept code, and disclosure.
- Whether production, staging, local forks, private testnets, or public testnets are permitted.

If anything is unclear, ask the program owner. Do not fill gaps with assumptions.

## Stop conditions

Stop immediately if you encounter real user data or credentials, change state outside your controlled test account, risk availability or integrity, reach an uncertain scope boundary, or interact with a third-party system not explicitly in scope.

Preserve only the minimum evidence needed. Do not download datasets, enumerate unrelated users, maintain access, or attempt lateral movement.

## High-risk activities

Do not perform denial-of-service, destructive actions, phishing, social engineering, persistence, malware deployment, or tests against real users unless the program explicitly authorizes the exact activity in writing.

A public blockchain deployment or public testnet is not automatically in scope. Some programs prohibit testing on mainnet and public testnets. Use local forks or local validators only when permitted and appropriate.

## Evidence handling

Use synthetic accounts and data whenever possible. Redact tokens, personal data, and internal identifiers. Store raw evidence locally with restricted access. Never commit secrets, private keys, seed phrases, session cookies, or confidential reports. Delete data when no longer needed or when policy requires it.

When program policy and this playbook differ, follow the stricter applicable requirement and ask for clarification.
