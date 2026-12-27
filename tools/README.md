# Tool Selection

Tools support a research question; they do not replace scope review, reasoning, or manual validation.

## Web and API

- **Burp Suite Community Edition** — intercept and inspect authorized HTTP traffic.
- **OWASP ZAP** — proxy-based testing and passive analysis; configure scope and request limits.
- **httpx** — probe explicitly authorized hosts and inspect HTTP metadata.
- **Katana** — crawl in-scope applications with conservative settings.
- **Nuclei** — template-driven checks; inspect templates, scope, and request impact before use.

## EVM and Solidity

- **Foundry** — local Solidity build, test, fuzz, and fork-based development.
- **Slither** — static analysis for Solidity code.
- **Echidna** — property-based smart-contract fuzzing.
- **Medusa** — smart-contract fuzzing.
- **Mythril** — symbolic execution for EVM bytecode.

## Solana

- **Anchor** — framework and local testing workflow for Solana programs.
- **Trident** — fuzzing framework for Solana programs.
- **Mollusk** — lightweight Solana program testing environment.

## Cross-cutting

- **Semgrep** — customizable static analysis across supported languages.
- **Gitleaks** — detect accidentally committed secrets in repositories.
- **Git** — track hypotheses, test cases, and regression fixes without committing sensitive artifacts.

## Tool hygiene

1. Read official documentation and license.
2. Pin versions for repeatable work.
3. Confirm the target and every resolved hostname are in scope.
4. Understand request volume, concurrency, retries, and side effects.
5. Start with passive or local modes.
6. Review every finding manually.
7. Keep credentials and raw evidence out of Git.

See the official links in the resources directory.
