# Threat Modeling Notes

Threat modeling makes assumptions explicit before testing.

## Define the system

Record assets (funds, identities, private data, privileged actions, availability), actors (anonymous users, authenticated roles, administrators, operators, validators, external services), entry points (routes, APIs, transactions, callbacks), trust boundaries, and dependencies.

## Ask boundary questions

- Who may initiate this action?
- Who verifies authorization, and where?
- Which values are trusted, derived, or user-controlled?
- What state must hold before and after the operation?
- What happens when a dependency is unavailable or returns unexpected data?
- Can an action be repeated, reordered, or partially completed?
- What is the recovery path after failure?

Keep the model small enough to update. Link each hypothesis to a component and a test. Record uncertainty rather than hiding it.
