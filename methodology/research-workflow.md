# Research Workflow

## 1. Read the rules

Create a scope record from the program's current policy. Capture assets, exclusions, allowed techniques, rate limits, and disclosure instructions. Re-check the policy when it changes.

## 2. Map assets and architecture

Identify major components and trust boundaries. For web systems, map routes, roles, APIs, and identity providers. For protocols, map contracts or programs, privileged roles, assets, oracles, bridges, and external dependencies.

Keep passive observations separate from active test results.

## 3. Form hypotheses

Turn observations into specific questions:

- Can a lower-privileged account access an object owned by another test account?
- Can an operation be replayed or performed in an invalid state?
- Does a contract rely on an external price or callback assumption?
- Can a client-supplied field override a server-side authorization decision?

Prioritize by plausible impact, reachability, and test safety.

## 4. Test minimally

Use the least invasive test that can confirm or reject the hypothesis. Prefer local environments, test accounts, mocks, and deterministic fixtures. Change one variable at a time and retain a clean baseline.

Do not run broad scanners or fuzzers until scope, rate, request volume, and side effects are understood and permitted.

## 5. Validate

A finding needs a precise component and precondition, a repeatable sequence, an observed result, a clear security boundary that was crossed, realistic impact, and evidence that excludes unrelated causes.

If it cannot be reproduced safely, label it unconfirmed.

## 6. Assess impact

Describe what an attacker with the stated capabilities could achieve, which assets or users are affected, and what limits the impact. Avoid inflated claims.

## 7. Report and clean up

Use the designated channel. Include a concise summary, environment, steps, impact, evidence, and remediation direction. Remove temporary accounts, test data, and artifacts when required.

## 8. Record lessons

Keep sanitized notes on what was tested, what was learned, and which assumptions were disproved. Never publish sensitive target information.
