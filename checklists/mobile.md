# Mobile Application Checklist

Use test builds and accounts provided or controlled by you.

## Application surface

- [ ] Identify supported platforms, versions, package identifiers, and in-scope backends.
- [ ] Map deep links, app links, exported components, and inter-app communication.
- [ ] Review WebViews, JavaScript bridges, and origin restrictions.
- [ ] Check debug flags and production build configuration.

## Local data

- [ ] Review storage of tokens, credentials, and sensitive application data.
- [ ] Check backup, logs, screenshots, clipboard, and crash reporting.
- [ ] Review keychain/keystore usage and access controls.
- [ ] Check cache and local database access boundaries.

## Network and identity

- [ ] Review TLS configuration and certificate validation behavior.
- [ ] Check authentication, token refresh, logout, and session revocation.
- [ ] Verify server-side authorization independently of client UI controls.
- [ ] Review OAuth redirect and deep-link handling.

## Platform integration

- [ ] Review permissions and exported components.
- [ ] Check intent filters, URL schemes, and universal/app links.
- [ ] Review biometric prompts and fallback behavior.
- [ ] Check clipboard and share-sheet exposure.

## Validation

- [ ] Use a dedicated test device or emulator.
- [ ] Avoid modifying other users' devices or accounts.
- [ ] Keep test data synthetic and remove it after testing.
