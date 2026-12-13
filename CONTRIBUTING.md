# Contributing & Verification Guidelines

## Local Verification Gate
Before tagging or exporting any Android/iOS build:
1. Run lint checks: `npx eslint src` (expected `0` errors).
2. Execute unit suites: `npx vitest run` (all `scanFaults`, `scanLimits`, & `coconutDetector` specs green).
3. Build Vite bundle & sync native wrappers: `npm run build && npx cap sync`.
4. Verify zero secrets/keys or hardcoded test emails exist in tracked files before committing.
