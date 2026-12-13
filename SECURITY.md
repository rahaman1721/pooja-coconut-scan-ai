# Security Architecture & Hardening — Pooja Coconut Scan AI

This repository documents the security posture and architectural safeguards designed for **Pooja Coconut Scan AI** (`com.poojascans.app`) and its companion **Enterprise Admin Console** (`pooja-admin-portal`).

## Authentication & Access Control
- **Amazon Cognito User Pools (SRP / JWT):** Admin and marketplace user sessions authenticate through AWS Cognito with email OTP verification (`autoVerifiedAttributes = ['email']`) and email-based password recovery.
- **PreSignUp Uniqueness Trigger:** Server-side AWS Lambda trigger enforces strict 1-email and 1-mobile uniqueness before confirming accounts.
- **Single-Device Session Displacement:** `deviceSessionService` detects active-session replacement on sign-in so stolen or stale sessions revoke cleanly on re-check.
- **Per-Device Daily Rate Limiting:** `authRateLimiter` enforces client/session throttling across login failures and OTP attempts.
- **Zero Hardcoded Credentials:** No passwords, signing secrets, or test credentials are stored in source repositories.

## Payment & Webhook Verification
- **PhonePe Business PG v2 Server-Side Signing:** OAuth bearer tokens (`O-Bearer`), checkout initiation, status polling, and refunds execute strictly on Vercel Serverless functions (`api/phonepe/*`).
- **SHA-256 Callback Verification:** Incoming webhook requests verify `Authorization` SHA-256 merchant callback hashes before crediting subscriptions or scan packs.

## OWASP ASVS & Transport Hardening
- **Strict Response Headers:** Enforces `Strict-Transport-Security`, `X-Frame-Options: SAMEORIGIN`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`, and `Content-Security-Policy` scannable by PhonePe, AWS AppSync, Cognito, S3, and OpenStreetMap endpoints.
- **Account Deletion Continuity:** Authenticated deletion removes both Cognito identities (`deleteUser`) and DynamoDB profile records via `ReAuthModal` confirmation while retaining device anti-abuse free-scan counters locally as anonymous integer usage state.
