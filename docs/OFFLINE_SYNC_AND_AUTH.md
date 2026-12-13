# Offline Resilience, Cross-User Isolation & Cognito Continuity

## Cold-Boot & Session Recovery
- `authStorage.init()` pre-seeds synchronously from `localStorage` and mirrors critical keys to Capacitor `@capacitor/preferences` with bounded per-key timeouts (`600ms–1100ms`) and a hard `3.2s` splash failsafe.
- Single-device displacement check (`verifyActiveDeviceSession`) prevents concurrent unauthorized device logins for single-device tiers.

## Cognito Continuity & Cross-User Purge
- `PreSignUp` AWS Lambda prevents duplicate email or mobile registrations (`1:1` binding).
- Switching accounts clears all prior scan caches, chat threads (`ChatMessage`), weekly analytics, and notifications via `purgeIfUserChanged` so records never leak across local sessions.
