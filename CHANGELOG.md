# Changelog — Pooja Coconut Scan AI

All notable verified milestones and engineering improvements across the mobile app and cloud platform.

## [v1.1.0 — Dec 2026 Release Series]

### 27 Dec 2026 — Production Release APK Refresh (`51.94 MB`) & Security Audit
- **Signed Release APK (`54,462,857` bytes / `51.94 MB`, SHA-256 `471d330fc...`):** Updated `apk/PoojaCoconutScanAI.apk` and GitHub Release `v1.1.0` asset bundling all `4` on-device TFLite models (`vision` `8.69 MB`, `audio` `5.50 MB`, `efficientdet_lite0` `4.39 MB`, `mobilenet_v3_small` `3.93 MB`).
- **APK Security Verification:** Audited all `770` APK entries & `99` bundled JS chunks (`0` `.env` files, `0` hardcoded secrets/private keys).

### 21 Dec 2026 — Production Release APK Refresh (`50.21 MB`) & Verification
- **Signed Release APK (`52,653,862` bytes / `50.21 MB`, SHA-256 `89486dd1c...`):** Re-built and published to GitHub Release `v1.1.0` bundling all `4` on-device TFLite neural network models (`vision/model.tflite`, `audio/model.tflite`, `detector/efficientdet_lite0.tflite`, `detector/mobilenet_v3_small.tflite`) alongside `both` dual-role routing, `/scan-proof/:scanId`, `UserChoiceBilling`, `UpgradeSubscription`, and hardened `AndroidManifest.xml` (`allowBackup="false"`, `usesCleartextTraffic="false"`, zero private keys).

### 20 Dec 2026 — Dual-Role `both` Routing, Store Billing Adapter & 7-Day QR Scan Proof
- **`both` Dual Buyer + Seller Mode (`AuthGuard.jsx`):** Unlocked simultaneous Buyer (`/home`, `/market`, `/add-batch`, `/physical-receipt`, `/refund-request`) and Seller (`/seller/*`, `/seller/premium`, `/seller/all-scans`) route access under a single authenticated session alongside `25`-scan Demo guest onboarding.
- **Dual-Mode Store Billing (`storeBillingService.js`):** Integrated **PhonePe Business UPI PG v2**, **Google Play User Choice Billing** (`@capgo/native-purchases` + `UserChoiceBilling`), and **Apple StoreKit 2** across `/upgrade` (`UpgradeSubscription.jsx`) and `/payment-success` (`PaymentSuccess.jsx`).
- **Cryptographic 7-Day Scan Proof (`/scan-proof/:scanId`):** Added shareable QR verification viewer (`ScanProofPage.jsx`) backed by `/api/scan-proof/:scanId` and AWS S3 Photo/Video/Audio playback.
- **Enterprise Admin Console Sync (`pooja.globaltubingscomponents.com`):** Added public landing/compliance routes (`/pricing`, `/contact`, `/payment-return`) and protected Admin controls (`/admin/reports`, `/admin/quality`, `/admin/recharges`, `/admin/directory`, `/admin/payments`, `/admin/support`, `/admin/broadcast`).

### 18–19 Dec 2026 — JSX Audit Guard, Safe Back Navigation & Release APK Refresh
- **Verified Code Quality & Unit Coverage (`32/32` Vitest):** Added automated JSX component definition audit (`jsxSafety.test.js`) ensuring zero undefined JSX components across all `src/*.js(x)` files alongside `eslint src` (`0` errors).
- **Navigation, Offline Queue & Modal Hardening:** Refined `useSafeBack`, `PermissionGate`, `PhotoModal`, `VideoModal`, `ScanDashboard`, `invoiceGenerator`, `unifiedScans`, and synced `AdminQualityOverride` (`GRADE A+` override support) & `UsersTable` coordinate parsing to `pooja-admin-portal`.
- **Signed Release APK (`48,914,830` bytes / `48.91 MB`):** Verified zero leaked private credentials, `android:allowBackup="false"`, and `android:usesCleartextTraffic="false"`.

### 17 Dec 2026 — 7-Day Validity PDFs, Failed Modality Tracking & Quota Gate Fix
- **Admin Capacity Scale (`UserInsightCard.jsx`):** Updated active user baseline from `500` to `100,000` for real-world telemetry accuracy.
- **Visual PDF Overhaul (`PDFGenerator.js`):** Fixed `80% / MED` speedometer label overlap, added explicit `Failed: ...` modality summary, and embedded a 7-day scan validity disclaimer across Mobile & Admin PDF exports.
- **Modality Failure Filters (`AllScans.jsx`, `ScanReportsTable.jsx`):** Added `SCN-...` Report ID lookup and `Sound Fail`, `Video Fail`, & `Photo Fail` filter chips.
- **Video Capture & Paid-Pack Exhaustion (`VideoModal.jsx`, `VideoAnalysisCard.jsx`, `scanLimits.js`):** Added `READ_MEDIA_VIDEO`, buffered chunk flush, codec fallback playback, and explicit `"Pay Before Next Scan"` gating after paid credit exhaustion.
- **Verified Build (`49,029,717` bytes APK):** `eslint src` (`0` err), `vitest` (`31/31` passed across `6` suites), Vite (`4,274` modules) & Gradle Release APK/AAB (`BUILD SUCCESSFUL`).

### 13 Dec 2026 — Visual Overhaul, Chat Schema & Strict Isolation
- **Gold & Diamond Card Redesign (`RechargePacksCard.jsx`, `index.css`):** Metallic Champagne Gold (`₹499`) and Midnight-Sapphire Diamond (`₹1,499`) cards with animated light sweeps, halo borders, and popup-safe PhonePe checkout fallback.
- **Dynamic Dashboards & Unified `72px` Bottom Navigation:** Staggered `CountUp` metrics, animated Recharts trend graphs, reactive period filters (`Today / This Week / This Month / All Time`), and zero-overlap bottom nav bars across Buyer, Seller, and Guest portals.
- **AWS `ChatMessage` AppSync Schema & Cross-User Purge:** Deployed `ChatMessage` schema and purged legacy mock conversations/locations; enforced strict `userId` scoping across Notifications, Chat, Weekly Reports, and account switching.
- **Single-Device Auto-Logout & Strict Non-Coconut Guard:** Remote session displacement checks (`verifyActiveDeviceSession`), gallery upload fallback on web/Android (`PermissionGate`, `PhotoModal`), and corroborated `No Coconut Detected (0%)` thresholds in `coconutDetector.js` and `ProcessingView.jsx`.
- **Quality & Build Verified:** ESLint `0` errors, Vitest `29/29` tests passed (`6` suites), Vite bundle + Gradle release APK/AAB compiled cleanly.

### 11 Dec 2026 — Auth Persistence & Mobile Role Isolation
- Fixed cold-boot splash recovery (`authStorage` synchronous seed + Cognito attribute restoration), strict mobile/admin role separation, native/web avatar capture (`avatarUpload.js`), and Delete My Account flow (`ReAuthModal`, `deleteUser`).
- Uploaded signed `49.03 MB` APK to GitHub Release `v1.1.0`.

### 10 Dec 2026 — Quota Engine, `₹0.59` Recharge Packs & Admin Recharges Hub
- Upgraded to 3-tier unified quota (**Demo 25 free scans**, **Gold 4,000 / 4 months**, **Diamond 15,000 / 8 months**) plus cumulative `₹0.59` 2-scan micro-packs and `10s` acoustic capture.
- Added `/admin/recharges` (`AdminRecharges.jsx`) and Admin Marketplace lock screens (`MarketplaceLockedView.jsx`, `AdminActivityLog.jsx`).

### 08–09 Dec 2026 — PhonePe Business PG v2 & MobileNetV2 Vision Model
- Deployed PhonePe PG v2 OAuth checkout, status polling, refund, and SHA-256 webhook verification serverless routes (`/api/phonepe/*`).
- Integrated `9.11 MB` Edge Impulse `MobileNetV2 160x160` TFLite model (`TFLITE_METADATA`), per-modality fault retake isolation (`scanFaults.js`), and hands-free audio cues (`scanChime.js`).
