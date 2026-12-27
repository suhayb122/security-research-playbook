# Reporting a Finding

A useful report lets the program owner reproduce the issue, understand its impact, and decide how to fix it.

## Recommended structure

1. **Title:** concise weakness and affected component.
2. **Summary:** what is wrong and why it matters.
3. **Affected asset:** exact in-scope URL, contract, program, version, or commit.
4. **Preconditions:** role, account state, configuration, and required setup.
5. **Reproduction:** minimal numbered steps using test accounts and synthetic data.
6. **Observed result:** what actually happened.
7. **Expected result:** the security property that should hold.
8. **Impact:** attacker capability, affected assets, and realistic constraints.
9. **Evidence:** redacted requests, responses, logs, traces, or local test output.
10. **Remediation direction:** the control or invariant that should be enforced.

## Quality checks

Reproduce from a clean state. Remove irrelevant steps and speculation. Redact credentials and personal data. Distinguish direct impact from possible downstream impact. Do not claim fund loss, account takeover, or privilege escalation unless demonstrated. Follow the program's severity rubric and disclosure process.

Use the finding report template in the templates directory.
