# Web and API Checklist

Use only against explicitly authorized assets and test accounts.

## Mapping

- [ ] Identify in-scope hosts, applications, API versions, and exclusions.
- [ ] Map routes, methods, content types, authentication, and user roles.
- [ ] Identify object identifiers and relationships between users, tenants, and resources.
- [ ] Record registration, login, recovery, invitations, billing, exports, and administration flows.

## Authentication and sessions

- [ ] Check account enumeration behavior without high-volume probing.
- [ ] Review password reset and recovery state transitions.
- [ ] Check session rotation after login and privilege changes.
- [ ] Verify expiration, revocation, and cookie attributes.
- [ ] Review MFA enrollment, recovery, and step-up authentication.

## Authorization

- [ ] Test object-level authorization using two accounts you control.
- [ ] Test function-level authorization across roles.
- [ ] Check tenant boundaries and ownership changes.
- [ ] Verify authorization on APIs, not only the UI.
- [ ] Check whether client-supplied fields affect privileged decisions.

## Input and business logic

- [ ] Review server-side validation and canonicalization.
- [ ] Check mass assignment and unexpected writable properties.
- [ ] Test workflow ordering and duplicate submissions with safe data.
- [ ] Review upload type, size, storage, and access controls.
- [ ] Check pagination, filtering, and export authorization.
- [ ] Assess rate limits only within published limits.

## API-specific

- [ ] Review token audience, scope, expiry, and issuer validation.
- [ ] Check CORS and content-type handling against the intended client model.
- [ ] Review GraphQL field and resolver authorization where applicable.
- [ ] Check webhook signature validation and replay protection in a controlled setup.
- [ ] Review versioning and deprecated endpoints.

## Evidence

- [ ] Use synthetic data and accounts you own.
- [ ] Capture the minimum request/response pair needed.
- [ ] Redact cookies, bearer tokens, personal data, and unrelated identifiers.
- [ ] Confirm the issue is reproducible and in scope.
