# Security Research Playbook

A practical knowledge base and toolkit for authorized security research, vulnerability discovery, and Web3 protocol assessment, covering web applications, APIs, EVM protocols, Solana programs, wallets, and mobile applications.

The workflow is straightforward: understand the rules, map the attack surface, form testable hypotheses, validate safely, and produce reproducible reports.

## Coverage
- **Web and APIs:** authentication, authorization, sessions, input handling, and business logic.
- **EVM and Solidity:** contract architecture, access control, accounting, external calls, and economic assumptions.
- **Solana:** account constraints, signer and ownership checks, PDA derivation, and CPI boundaries.
- **Wallets and signing:** transaction intent, signing flows, chain handling, and key-management boundaries.
- **Mobile:** local storage, transport security, deep links, WebViews, and authentication.

## Start here
1. Read [Rules of Engagement](methodology/rules-of-engagement.md).
2. Follow the [Research Workflow](methodology/research-workflow.md).
3. Select a [domain checklist](checklists/).
4. Choose tools from [Tool Selection](tools/).
5. Record evidence with the [Finding Report](templates/finding-report.md).
6. Use the [Reporting Guide](methodology/reporting.md).

## Repository map
| Path | Purpose |
| --- | --- |
| fundamentals/ | Core concepts and vulnerability reasoning |
| methodology/ | Scope, workflow, threat modeling, reporting |
| checklists/ | Domain-specific review checklists |
| tools/ | Tool selection and safe usage notes |
| labs/ | Local-only exercises |
| templates/ | Research notes and report templates |
| resources/ | Primary documentation and standards |

## Operating principles
- Written authorization and explicit scope come before testing.
- Program policy takes precedence over this playbook and tool defaults.
- Prefer passive discovery and local reproductions where possible.
- Do not access, modify, exfiltrate, or retain data that is not yours.
- Avoid denial-of-service, destructive actions, social engineering, persistence, and tests involving real users unless explicitly authorized in writing.
- Never expose private keys, seed phrases, access tokens, personal data, or confidential program information.
- A scanner result is a lead, not a confirmed vulnerability. Validate manually and minimize impact.
- Report through the program's designated channel.

## Responsible use
This material supports education and security work performed with explicit authorization. It is not permission to test any system. Read the current scope, exclusions, rate limits, safe-harbor terms, and disclosure requirements before engaging with a live target. Some programs prohibit testing on production networks or public testnets. When in doubt, stop and ask.

## Contributions and license
See [CONTRIBUTING.md](CONTRIBUTING.md). Original repository material is released under the [MIT License](LICENSE), unless otherwise noted. Third-party tools, documents, and trademarks remain subject to their owners' terms.
