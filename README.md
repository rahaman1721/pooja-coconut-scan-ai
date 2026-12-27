<div align="center">
  <img src="assets/animated-banner.svg" width="100%" alt="Pooja Coconut Scan AI — Mobile Edge AI" />
</div>

# 🥥 Pooja Coconut Scan AI — Multimodal Edge AI Agricultural Platform

<div align="center">

### **Industrial On-Device Multimodal AI (Vision • Video • Acoustic Audio), 100% Offline Inference, Zero-Barrier Guest Scanning & 7-Day Escrow B2B Marketplace**

[![React 19](https://img.shields.io/badge/Frontend-React_19_%2B_Vite-61dafb?style=for-the-badge&logo=react)](https://react.dev/)
[![Mobile Runtime](https://img.shields.io/badge/Mobile-Capacitor_Android%2FiOS-119EFF?style=for-the-badge&logo=capacitor)](https://capacitorjs.com/)
[![AI Engine](https://img.shields.io/badge/Edge_AI-TensorFlow_Lite_INT8-FF6F00?style=for-the-badge&logo=tensorflow)](https://www.tensorflow.org/lite)
[![Cloud Backend](https://img.shields.io/badge/Cloud-AWS_Amplify_Gen_2-FF9900?style=for-the-badge&logo=amazonaws)](https://aws.amazon.com/amplify/)
[![GraphQL](https://img.shields.io/badge/API-AWS_AppSync_GraphQL-E10098?style=for-the-badge&logo=graphql)](https://aws.amazon.com/appsync/)
[![Database](https://img.shields.io/badge/Database-Amazon_DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb)](https://aws.amazon.com/dynamodb/)
[![Privacy](https://img.shields.io/badge/Privacy-Report--Only_Cloud_Sync-success?style=for-the-badge)]()
[![Escrow](https://img.shields.io/badge/Fintech-7--Day_Escrow_Hold-blue?style=for-the-badge)]()

<br/>

Architected & Engineered by **[Obaidhur Rahaman A](https://rahaman1721.framer.website)** · Mobile App Developer (Android Production · iOS In Development) · Full Stack Developer & UI/UX Designer  
*Transforming the multi-billion dollar South Indian coconut supply chain via edge computing, acoustic spectrometry, and unforgeable digital certificates.*

</div>

---

## 📱 Production Deliverables & Live Links

| Artifact | Production Link | Description |
|---|---|---|
| **Android APK** | [⬇️ Download Production Release v1.1.0 (Dec 27, 2026)](https://github.com/rahaman1721/pooja-coconut-scan-ai/releases/tag/v1.1.0) | Complete **54,462,857-byte (`51.94 MB`)** signed Android APK package bundling **4 on-device TFLite models** (`vision` `8.69 MB`, `audio` `5.50 MB`, `efficientdet_lite0` `4.39 MB`, `mobilenet_v3_small` `3.93 MB`), unified **`both` dual Buyer+Seller routing**, `25`-scan Demo onboarding, `/scan-proof/:scanId` 7-day QR proofs, **PhonePe PG v2 + Google Play User Choice Billing + StoreKit 2**, `NO_COCONUT_DETECTED (0%)` rejection gate, Cognito `PreSignUp` 1:1 Lambda, Single-Device session guard, and hardened `AndroidManifest` (`32/32` Vitest tests, `0` ESLint errors). |
| **Admin Web Console** | [🌐 Live Enterprise Dashboard](https://pooja.globaltubingscomponents.com/admin/login) | Real-time scan telemetry, S3 Photo/Video/Audio playback, user geospatial mapping, Recharged ledger, PhonePe PG v2 webhooks & quality arbitration. |
| **Security & Privacy** | [🛡️ SECURITY.md](SECURITY.md) · [🔒 PRIVACY.md](PRIVACY.md) | AWS Cognito `PreSignUp` trigger, single-device session enforcement, PhonePe SHA-256 webhook verification & DPDP Act 2023 compliance. |
| **Release Changelog** | [📝 CHANGELOG.md](CHANGELOG.md) | Dec 08–27 verified updates: `51.94 MB` APK refresh (`4` TFLite models), `both` dual Buyer+Seller mode, Store Billing (`PhonePe PG v2` / `UserChoiceBilling`), `/scan-proof/:scanId`, Gold/Diamond UI, AWS `ChatMessage` & `No Coconut = 0%` checks. |

<div align="center">
  <br/>
  <h3>🥥 Production Edge AI & Marketplace Platform Walkthrough</h3>
  <p><sub>On-Device Multimodal AI Grading (Vision • Acoustic Audio • Ripeness Telemetry)</sub></p>
  <br/>
  <p align="center">
    <img src="docs/screenshots/01-ai-grading-inference.png" alt="AI Coconut Grading Telemetry" width="250" style="border-radius: 14px; margin: 4px;" />
    <img src="docs/screenshots/02-internal-defects-scan.png" alt="Internal Copra Defect Scan" width="250" style="border-radius: 14px; margin: 4px;" />
    <img src="docs/screenshots/03-farm-marketplace-b2b.png" alt="Direct B2B Farm Marketplace" width="250" style="border-radius: 14px; margin: 4px;" />
  </p>
  <br/>
</div>

---

## 1. Project Title, Badges & Vision

### 🌾 The Vision: Standardizing Agricultural Quality at the Edge
The coconut supply chain across South India (Pollachi, Kangeyam, Thanjavur, Madurai) trades millions of nuts daily across smallholder groves, wholesale mandis, copra drying yards, and commercial oil extraction mills. Historically, the industry suffered from three critical systemic failures:
1. **Subjective Human Grading & Visual Errors:** Manual sorters miss hairline shell micro-fractures and microscopic *Aspergillus niger* fungal spore colonies around the soft germination eye.
2. **Destructive Water & Kernel Guesswork:** Estimating water volume and copra thickness traditionally required destructive cracking of sample nuts or unreliable manual knuckle-tapping.
3. **Severe Payment Risk & Exploitation:** Farmers faced arbitrary post-delivery rejections, delayed payments, and unilateral price deductions after dispatches arrived at destination warehouses.

**Pooja Coconut Scan AI** solves this through a **multimodal on-device edge AI platform**. Operating **100% offline without cellular coverage**, it processes **High-Res Images**, **30fps Continuous Conveyor Video**, and **Acoustic Audio Tapping Resonance** to generate instant cryptographic quality certificates backed by a **7-Day Escrow Payment Hold**.

---

## 2. Exhaustive Module & Feature Breakdown

### 📸 Module A: Multimodal AI Scanning Engine (100% Offline)
- **High-Res Computer Vision (Static Image Mode)**:
  - Custom-trained MobileNetV3-Large INT8 quantized neural network executing via Android NNAPI / GPU delegates.
  - Sub-millimeter shell fracture detection and dehusked mechanical stress damage identification.
  - Surface pathogen segmentation identifying white/black mold (*Aspergillus*, *Fusarium*) around the calyx eye.
  - Automated dimensional classification estimating diameter, circumference, and grade category (Grade A Export, Grade B Domestic, Reject).
  - Adaptive on-device image compression scaling raw 12MP/48MP camera frames down to $<120\text{ KB}$ WebP/JPEG formats, preserving high-frequency edges while conserving local storage.
- **Continuous Conveyor Video Stream (Sorting Bay Mode)**:
  - Real-time 30fps lightweight SSD-MobileNet object tracking designed for wholesale packing facilities and conveyor sorting tables.
  - Automated batch throughput counter (up to 140 nuts/minute) tracking cumulative Grade A, B, and Reject tallies.
  - Visual color-coded bounding boxes with automated audio alert triggers upon reject identification.
- **Acoustic Audio Resonance Spectrometry (Tapping Mode)**:
  - Standardizes traditional knuckle-tapping by capturing 1.5-second acoustic impact audio through the mobile microphone.
  - On-device Fast Fourier Transform (FFT) generating a 128-band Mel-frequency spectrogram.
  - 1D-CNN classifies fundamental resonant pitch ($f_0$) and decay damping constant ($\tau$):
    - **450–600 Hz (High Resonant Ring):** Dense, fully water-filled cavity with high turgor pressure.
    - **$<300\text{ Hz}$ (Dull Low Thud):** Desiccated, empty, or spoiled internal copra without cracking the shell.
- **Multimodal Confidence Fusion**: Combines visual, video, and acoustic probability scores into an aggregate certified quality rating in under 120ms.

### ⚡ Module B: Zero-Barrier Guest Mode, `both` Dual-Role Mode & Session Security
- **Zero-Login Instant Scanning**: Anyone can download the app and scan immediately without entering a phone number, email, or waiting for an SMS OTP (`/guest-dashboard`, `/scan-guest-flow`).
- **25 Free Demo Trial Scans (`DEMO_FREE_LIMIT`)**: Guest and newly onboarded accounts receive **25 complimentary multimodal scans** tracked cleanly across sessions.
- **Unified `both` Dual-Role Access (`Buyer + Seller`)**: In addition to dedicated `buyer` and `seller` roles (`AuthGuard.jsx`), users with **`role = 'both'`** unlock **all Buyer AND Seller route trees** inside one session (scanning, batch publishing, bargaining, escrow orders, payouts, and receipts without switching accounts).
- **Single-Device & Plan-Tiered Session Enforcement (`deviceSessionService.js`)**: Tracks active device UUIDs in DynamoDB `UserProfile.activeSessions` (`1` active device for `guest`/`buyer`/`seller`/`both`/`demo`/`gold`, `2` simultaneous devices for `diamond` with oldest-session eviction, and `5` for `admin`).
- **Hardware Permission Management**: Transparent, context-aware permission requests for Camera2 API, AudioRecord, GPS Location, Media Video, and Notifications (`/permissions`).

### 🔒 Module C: Privacy-by-Design & Report-Only Cloud Sync
- **Device-Only Sandboxed Media Vault**: Raw camera photographs, video feeds, and microphone audio recordings **NEVER leave the mobile device**.
- **Bandwidth-Conservative Metadata Sync**: Only lightweight JSON audit certificates are synced to AWS DynamoDB:
  - `scanId`, `timestamp`, `compositeGrade`, `defectConfidence`, `acousticResonanceHz`, `waterVolumeEstimate`, `geoHash`, and local SHA-256 image hashes.
- **Dispute-Only Evidence Verification**: Raw compressed images remain isolated locally, uploaded via pre-signed S3 URLs only if a formal buyer dispute is triggered.

### 🛒 Module D: B2B Agricultural Marketplace
- **Seller Batch Publishing**: 1-Click creation of wholesale lots directly from certified scan reports, specifying volume (nut count or metric tonnes), location, and base price.
- **Interactive Price Bargaining & Counter-Offers**: `BuyerBargainPage.jsx` and `SellerNegotiation.jsx` facilitate real-time offer negotiations with counter-proposal limits.
- **Direct Real-Time Messaging**: In-app buyer-seller chat (`BuyerChat.jsx`, `SellerChat.jsx`) for logistics coordination and vehicle dispatch timing.
- **Live Mandi Benchmark Indexing**: Real-time agricultural commodity prices across Pollachi, Kangeyam, Vellore, Thanjavur, and Madurai APMC markets.
- **Golden Seller Certification**: Visual trust verification badges awarded to farms consistently supplying $>95\%$ Grade A lots.

### 💳 Module E: Dual-Mode Billing, Recharge Packs & 7-Day Escrow Fintech
- **Unified Dual-Mode Billing Adapter (`storeBillingService.js`, `/upgrade`, `/payment-success`)**:
  - **Direct APK & Web**: **PhonePe Business UPI PG v2** OAuth checkout, order status polling, and SHA-256 webhook verification.
  - **Google Play Store (`user_choice` mode)**: **Google Play User Choice Billing** (`@capgo/native-purchases` + native `UserChoiceBilling` Capacitor plugin + 24h external transaction reporting) letting Android Play users choose Play Billing or PhonePe UPI.
  - **Apple App Store (`store_iap` mode)**: Native StoreKit 2 billing via `@capgo/native-purchases`.
  - **Plans & Recharge Packs**: **Demo** (`25` free scans), Champagne **Gold** (`4,000` scans / 4 months), Midnight-Sapphire **Diamond** (`15,000` scans / 8 months, `2` devices), plus `₹0.59` / `2–50` scan top-up packs (`pooja_scan_pack_2/5/10/25`).
- **7-Day QR Cryptographic Scan Proof (`/scan-proof/:scanId`)**: Publicly verifiable 7-day proof certificates loading from `/api/scan-proof/:scanId` with S3 signed Photo, Video, and Acoustic Audio playback plus live expiry countdowns.
- **7-Day Escrow & Payment Tracking (`/refund-request`, `/refund-track`, `/send-money`, `/physical-receipt`)**: Automated escrow hold vault, refund workflows, PhonePe/UPI settlements, `BatchStudio` multi-region workspace, and printable PDF/QR receipts (`jsPDF` + `qrcode`).

### 💻 Module F: Enterprise Admin Web Console (`pooja.globaltubingscomponents.com`)
- **Live Admin Console Deployment**: Hosted at **[https://pooja.globaltubingscomponents.com/admin/login](https://pooja.globaltubingscomponents.com/admin/login)** (also accessible via `/admin/*` routes), sharing the unified **AWS Amplify Gen 2** Cognito, AppSync GraphQL, DynamoDB, and S3 backend.
- **Executive Telemetry & Scan Registry (`/admin/dashboard`, `/admin/reports`)**: Real-time `100,000`-user scale telemetry, Recharts graphs, modality failure filters (`Photo Fail`, `Video Fail`, `Sound Fail`), and `SCN-...` lookup.
- **Quality Override, Recharges & Disputes (`/admin/quality`, `/admin/recharges`, `/admin/payments`)**: `GRADE A+` manual inspector overrides, live subscription/recharge pack ledger (`AdminRecharges.jsx`), and marketplace feature locks (`/admin/trade`, `/admin/disputes`, `/admin/conversations`, `/admin/reviews` via `MarketplaceLockedView.jsx`).
- **User Directory, Broadcasts & Live Support (`/admin/directory`, `/admin/broadcast`, `/admin/support`, `/admin/settings`)**: Geospatial mapping via **Leaflet / React-Leaflet**, role moderation (`buyer`, `seller`, `both`, `admin`), push notifications, and real-time AWS `ChatMessage` / `SupportTicket` desks.
- **Public Storefront, Pricing & Compliance Routes (`/pricing`, `/contact`, `/privacy`, `/terms`, `/refund-policy`, `/account-deletion`, `/payment-return`)**: Complete Play Store, Apple App Store, PhonePe PG, and India DPDP Act 2023 compliance endpoints.

---

## 3. System Architecture & Tech Stack

```mermaid
flowchart TD
    subgraph ClientLayer ["📱 Mobile Client (React 19 + Capacitor Android/iOS)"]
        GuestMode["⚡ Zero-Barrier Guest Scanner\n(25 Free Demo Scans • No Auth)"]
        DualRole["🔀 Unified Role Router\n(Buyer • Seller • Both Dual-Role)"]
        MultimodalEngine["📸 Vision • 🎥 Video • 🎙️ Acoustic DSP\n(TensorFlow Lite INT8)"]
        PrivateSandbox[("🔒 Device-Only Private Media Vault\n(Raw Pics NEVER Leave Phone)")]
        ReportGen["Structured JSON Report Generator"]
        OfflineSyncQueue[("Offline Delta Sync Queue (SQLite)")]
    end

    subgraph AWSCloud ["☁️ AWS Amplify Gen 2 Serverless Cloud"]
        CognitoPools["Amazon Cognito Multi-Role Auth\n(Buyer / Seller / Both / Guest / Admin)"]
        AppSyncAPI["AWS AppSync GraphQL API\n(Real-Time WebSockets)"]
        DynamoDB[("Amazon DynamoDB\n(Scan Reports, Orders, Escrow)")]
        S3Storage[("Amazon S3\n(Encrypted Dispute Evidence Only)")]
    end

    subgraph EscrowAndAdmin ["💳 Escrow & Enterprise Console"]
        EscrowEngine["7-Day Payment Hold Escrow Vault\n(Automatic Farmer Payouts)"]
        VercelAdmin["💻 React 19 Enterprise Admin Console\n(Geospatial Map & Dispute Moderation)"]
    end

    GuestMode --> MultimodalEngine
    MultimodalEngine --> PrivateSandbox
    MultimodalEngine -->|"Certified Grade (<120ms)"| ReportGen
    ReportGen -->|"Report Metadata Only"| OfflineSyncQueue

    OfflineSyncQueue <-->|"Auto-Sync via Amplify Client"| AppSyncAPI
    AppSyncAPI <--> CognitoPools
    AppSyncAPI <--> DynamoDB
    AppSyncAPI <-->|"GraphQL Subscriptions"| VercelAdmin

    DynamoDB --> EscrowEngine
    EscrowEngine -->|"7 Days Pass (No Dispute)"| Payout["Direct Bank Payout Release"]
    EscrowEngine -->|"Quality Dispute Raised"| VercelAdmin
```

| Layer | Technologies & Libraries | Architectural Purpose |
|---|---|---|
| **Mobile Frontend** | React 19, Vite 7, Tailwind CSS, Framer Motion, Leaflet, Recharts | High-performance mobile client with 60fps view transitions, geospatial maps & telemetry charts. |
| **Native Runtime** | Capacitor 8 (Android & iOS), Camera, Geolocation, Filesystem, Local Notifications, Dialog, Share | Native Camera2/Video, AudioRecord buffer, GPS reverse-geocoding & offline persistence bridges. |
| **Edge AI Engine** | TensorFlow Lite (`MobileNetV2`), MediaPipe (`tasks-vision`, `tasks-audio`) | 100% offline multimodal inspection (`NO_COCONUT_DETECTED` guard, Photo + 6s Video + 10s Audio). |
| **Fintech & Billing** | PhonePe Business PG v2, `@capgo/native-purchases` (Google Play UCB / StoreKit 2), Razorpay Escrow | Dual-mode digital plan billing + direct UPI marketplace escrow (`jsPDF` + `qrcode` receipts). |
| **Cloud Framework** | AWS Amplify Gen 2, AWS Lambda (`PreSignUp`, webhook & verification handlers) | Declarative serverless backend, 1:1 Email/Mobile deduplication & signed payment webhooks. |
| **API & Real-Time** | AWS AppSync (GraphQL), `ChatMessage` schema | Real-time WebSocket chat subscriptions and offline delta synchronization. |
| **Database & Storage** | Amazon DynamoDB (8 models), Amazon S3 | High-throughput persistence for scans, users, orders, tickets & 7-day media proofs. |
| **Auth & Security** | Amazon Cognito, `deviceSessionService` | JWT role RBAC (`buyer`, `seller`, `both`, `guest`, `admin`) & single/multi-device enforcement. |
| **Admin Web Console** | React 19, Cognito Group `admin`, Vercel (`pooja.globaltubingscomponents.com`) | Geospatial telemetry, `AdminRecharges`, quality override, live support & policy routes. |

---

## 4. Complete Folder Structure

```
pooja-scans-app/
├── amplify/                              # AWS Amplify Gen 2 Backend Infrastructure
│   ├── auth/pre-sign-up/                 # Cognito User Pool & 1:1 Email/Phone PreSignUp Lambda
│   ├── data/resource.ts                  # DynamoDB (8 models) & AppSync GraphQL schema ('buyer'|'seller'|'both'|'admin')
│   ├── functions/                        # verifyPayment & payment webhook serverless handlers
│   └── storage/                          # Amazon S3 bucket policies & 7-day media access rules
├── android/                              # Capacitor 8 Android Native Project (targetSdk 36)
│   ├── app/src/main/assets/              # Bundled MobileNetV2 TFLite models (Vision & Audio)
│   └── app/src/main/java/                # Custom native audio, camera & UserChoiceBilling plugins
├── scripts/
│   └── build-store.mjs                   # Multi-target store builds (phonepe, playstore, playstore-ucb, appstore)
├── src/                                  # React 19 Application Source Code
│   ├── components/                       # Modular UI Components
│   │   ├── admin/                        # Dispute review dockets, telemetry & quality override tables
│   │   ├── buyer/                        # Order cards, shipping manifest, refund flows & bargain modals
│   │   ├── chat/                         # Real-time AWS AppSync WebSocket messaging UI
│   │   ├── common/                       # ScanPlansScreen, RechargePacksCard, LegalPages, bottom navs
│   │   ├── guest/                        # 25-free-scan counters & zero-login GuestDashboard widgets
│   │   ├── marketplace/                  # B2B product cards & mandi benchmark trackers
│   │   ├── negotiation/                  # Counter-offer sliders & agreement triggers
│   │   ├── payment/                      # 7-day escrow status, PhonePe & store checkout UI
│   │   └── scan/                         # Camera viewfinder, 360° video HUD & 10s acoustic mic meters
│   ├── hooks/                            # useNetworkStatus.js, usePermissions.js, useSafeBack.js
│   ├── pages/                            # Application Views (Single-Role & Unified 'both' Dual-Role)
│   │   ├── buyer/                        # Home, Marketplace, Bargain, Tracking, PhysicalReceipt, PaymentSuccess
│   │   ├── common/                       # GuestDashboard, BatchStudio, ScanProofPage, UpgradeSubscription, AllScans
│   │   ├── seller/                       # SellerHome, AddBatch, Listings, Orders, Payouts, SellerPremium, Certificate
│   │   └── ScanFlow.jsx                  # Unified Multimodal Scanning Canvas (Guest, Buyer, Seller & 'both')
│   ├── routes/                           # Role-Isolated & 'both' Dual-Role Router Tree
│   │   ├── AppRoutes.jsx                 # Root routes (/upgrade, /payment-success) & role guards
│   │   ├── AuthGuard.jsx                 # Enforces single role OR unified 'both' (Buyer + Seller) access
│   │   ├── BuyerRoutes.jsx               # Buyer & 'both' role screens (/home, /market, /add-batch, /physical-receipt)
│   │   ├── SellerRoutes.jsx              # Seller & 'both' role screens (/seller/*, /seller/premium, /seller/certificate)
│   │   ├── CommonRoutes.jsx              # Guest, Onboarding, /scan-proof/:scanId & Play/App Store legal routes
│   │   └── AdminRoutes.jsx / AdminGuard  # Mobile & Web Admin route protection
│   ├── services/                         # Core Business Logic, Cloud & Billing Adapters
│   │   ├── awsService.js                 # AppSync GraphQL, DynamoDB & S3 signed URL layer
│   │   ├── deviceSessionService.js       # Device session guard (Guest/Buyer/Seller/Both/Gold=1, Diamond=2, Admin=5)
│   │   ├── offlineQueueService.js        # SQLite offline transaction delta sync queue
│   │   ├── phonepeService.js             # PhonePe Business UPI PG v2 checkout & verification
│   │   ├── storeBillingService.js        # Google Play User Choice Billing & Apple StoreKit 2 (@capgo/native-purchases)
│   │   └── rechargeCheckout.js / paymentService.js # Unified plan checkout & 7-day escrow flows
│   ├── utils/                            # Audio FFT parsers, image compressors, scanLimits, PDFGenerator
│   └── App.jsx                           # Application root with hardware back-button listener
└── capacitor.config.json                 # Capacitor 8 app ID, native plugins & splash configuration
```

---

## 5. Complete Route Inventory (`Guest`, `Buyer`, `Seller`, `both` Dual-Role & `Admin`)

> **`both` Dual-Role Support (`AuthGuard.jsx`):** Accounts provisioned with **`role = 'both'`** bypass single-role redirects (`role !== requiredRole && role !== 'both'`) and unlock **all Buyer + Seller routes simultaneously**, alongside shared billing, proof verification, and compliance views.

### A. Public, Guest, Billing & Compliance Routes (`AppRoutes.jsx` & `CommonRoutes.jsx`)

| Route | Component | Access | Purpose |
|---|---|---|---|
| `/` | `Splash.jsx` | Public | Cold-boot session recovery & role-aware initial routing |
| `/permissions` | `PermissionsScreen.jsx` | Public | Camera, Microphone, Location, Media & Notification gate |
| `/guest-dashboard` | `GuestDashboard.jsx` | Guest / Any | Zero-login scanner dashboard tracking `25` free Demo scans |
| `/guest-market` · `/guest-profile` | `GuestLockedPage.jsx` | Guest | Auth-gated prompts previewing marketplace & profile tabs |
| `/onboarding` | `Onboarding.jsx` | Public | Cognito OTP sign-up / login (`buyer`, `seller`, `both`) & account restore |
| `/scan-guest-flow` · `/role-select` | `ScanFlow.jsx` | Guest | Guided 3-step guest multimodal AI inspection workflow |
| `/quality-report` | `QualityReport.jsx` | Any | Certified multimodal quality report with `7`-day PDF export |
| `/scan-proof` · `/scan-proof/:scanId` | `ScanProofPage.jsx` | Public / QR | `7`-day verifiable scan proof viewer with S3 Photo/Video/Audio playback |
| `/upgrade` | `UpgradeSubscription.jsx` | Guest / Buyer / Both / Seller | Demo / Gold / Diamond plans & scan recharge pack store (`PhonePe` / `Play UCB` / `Apple IAP`) |
| `/payment-success` | `PaymentSuccess.jsx` | Guest / Buyer / Both / Seller | Real verified PhonePe PG v2 return & quota unlock screen |
| `/privacy` · `/terms` | `PrivacyPolicy.jsx` / `LegalPages.jsx` | Public | Google Play, Apple App Store & India DPDP Act 2023 disclosures |
| `/refund-policy` · `/cookie-policy` | `LegalPages.jsx` | Public | Recharge cancellation, refund terms & session storage disclosure |
| `/account-deletion` | `LegalPages.jsx` | Public | Self-service account & PII deletion request route |
| `/error` | `ErrorScreen` | Public | Graceful 404 & navigation recovery screen |

### B. Buyer Role Routes (Also Unlocked for **`both`** Dual-Role Mode — `BuyerRoutes.jsx`)

| Route | Component | Purpose |
|---|---|---|
| `/home` · `/market` | `Home.jsx` · `Marketplace.jsx` | Buyer home hub & wholesale coconut lot marketplace |
| `/add-batch` | `BatchStudio.jsx` | Multi-region crop batch creator & lot configurator |
| `/scan` · `/all-scans` | `ScanFlow.jsx` · `AllScans.jsx` | Multimodal scanner & filterable `SCN-...` scan vault (`Photo/Video/Sound Fail` filters) |
| `/history` · `/weekly-report` | `History.jsx` · `WeeklyReport.jsx` | Order/scan audit trail & animated Recharts weekly analytics |
| `/bargain` · `/p2p-chat` · `/p2p-chat-detail` | `BuyerBargainPage.jsx` · `Conversations.jsx` · `BuyerChat.jsx` | Real-time counter-offer negotiation & AppSync P2P buyer–seller messaging |
| `/send-money` · `/tracking` · `/shipping` | `SendMoney.jsx` · `OrderTracking.jsx` · `ShippingManifest.jsx` | Escrow payments, live dispatch tracking & logistics manifest |
| `/physical-receipt` | `PhysicalReceipt.jsx` | Printable QR gate-pass & itemized settlement receipt |
| `/refund-request` · `/refund-track` | `RefundRequest.jsx` · `RefundTrack.jsx` | 7-day inspection refund claim submission & status tracker |
| `/rate-order` · `/notifications` · `/chat` · `/profile` | `OrderRating.jsx` · `BuyerNotifications.jsx` · `BuyerChatSupport.jsx` · `Profile.jsx` | Supplier rating, push alerts, admin support desk & buyer account settings |

### C. Seller Role Routes (Also Unlocked for **`both`** Dual-Role Mode — `SellerRoutes.jsx`)

| Route | Component | Purpose |
|---|---|---|
| `/seller` · `/seller/home` | `SellerHome.jsx` | Farmer/Seller cockpit with live yield, scan & revenue telemetry |
| `/seller/scan` · `/seller/all-scans` | `ScanFlow.jsx` · `AllScans.jsx` | Seller multimodal grading scanner & complete lot inspection registry |
| `/seller/listings` · `/seller/listings/new` | `SellerListings.jsx` · `SellerAddBatch.jsx` | Wholesale batch catalog & 1-click scan-to-listing publisher |
| `/seller/orders` · `/seller/negotiation` | `SellerOrders.jsx` · `SellerNegotiation.jsx` | Incoming B2B order management & buyer counter-offer approvals |
| `/seller/earnings` · `/seller/payouts` | `SellerEarnings.jsx` · `Payouts.jsx` | Net earnings telemetry & 7-day escrow bank payout ledger |
| `/seller/weekly-report` · `/seller/certificate` | `SellerWeeklyReport.jsx` · `GoldenSellerCertificate.jsx` | Weekly farmer performance report & verified Golden Seller badge certificate |
| `/seller/p2p-chat` · `/seller/p2p-chat-detail` · `/seller/chat` | `SellerConversations.jsx` · `SellerChat.jsx` · `SellerChatSupport.jsx` | Direct buyer P2P threads & live Admin support channel |
| `/seller/notifications` · `/seller/profile` · `/seller/premium` | `SellerNotifications.jsx` · `SellerProfile.jsx` · `SellerPremium.jsx` | Seller alert feed, bank/UPI profile settings & seller subscription plans |

### D. Enterprise Admin Web Console & Mobile Admin Routes (`pooja-admin` & `AdminRoutes.jsx`)

| Route | Component | Access / State | Operational Purpose |
|---|---|---|---|
| `/pricing` · `/contact` · `/payment-return` | `PublicLandingPage.jsx` · `PublicPaymentReturn.jsx` | Public Web (`pooja.globaltubingscomponents.com`) | Live product pricing, support contact & PhonePe return handler |
| `/privacy` · `/terms` · `/refund-policy` · `/account-deletion` | `PublicLegalPages.jsx` · `PublicLandingPage.jsx` | Public Web | Play Store, Apple App Store & PhonePe PG compliance URLs |
| `/admin/login` | `AdminLogin.jsx` | Public | Cognito `admin`-group verified portal authentication |
| `/admin` · `/admin/dashboard` | `AdminDashboard.jsx` | Protected (`admin`) | `100,000`-user scale KPIs, live scan telemetry & weekly analytics |
| `/admin/reports` · `/admin/quality` | `ScanReportsPage.jsx` · `AdminQualityOverride.jsx` | Protected (`admin`) | Modality failure filters, `SCN-...` lookup & `GRADE A+` manual overrides |
| `/admin/recharges` · `/admin/payments` | `AdminRecharges.jsx` · `AdminPayments.jsx` | Protected (`admin`) | Gold/Diamond & scan-pack recharge ledger + payout/escrow tracking |
| `/admin/directory` · `/admin/broadcast` | `UserDirectory.jsx` · `AdminNotifications.jsx` | Protected (`admin`) | Geospatial Leaflet map directory (`buyer`/`seller`/`both`) & push broadcasts |
| `/admin/support` · `/admin/settings` | `SupportDesk.jsx` · `AdminSettings.jsx` | Protected (`admin`) | Live customer support ticket queue & platform configuration |
| `/admin/trade` · `/admin/disputes` · `/admin/conversations` · `/admin/reviews` | `MarketplaceLockedView.jsx` / Mobile `AdminRoutes` | Protected (`admin`) | Trade monitor, escrow disputes, P2P audits & reviews *(guarded by Marketplace lock toggle on web console)* |

### E. Core AWS AppSync / DynamoDB Data Models (`amplify/data/resource.ts`)

1. **`UserProfile`** — `userId`, `email`, `phone`, `role` (`buyer` | `seller` | `both` | `guest` | `admin`), `subscriptionPlan` (`demo` | `gold` | `diamond`), `subscriptionGrantId`, `subscriptionScansTotal`, `subscriptionExpiresAt`, `activeSessions`, `accountCreatedMonth`
2. **`Inspection`** — `inspectionId`, `tradeId`, `aiGradeScore`, `aiGradeLabel`, `moistureLevel`, `shellIntegrity`, `defectPercentage`, `imageUrl`, `videoUrl`, `audioUrl`, `reportDataUrl`, `isApproved`
3. **`Trade`** — `tradeId`, `buyerId`, `sellerId`, `coconutVariety`, `quantityKg`, `pricePerKg`, `totalAmount`, `status`, `aiGradeScore`, `aiGradeDetails`
4. **`EscrowPayment`** — `paymentId`, `tradeId`, `buyerId`, `sellerId`, `amount`, `status` (`initiated` | `held` | `released` | `refunded` | `disputed`), `platformFee`, `gstOnFee`, `netSellerAmount`
5. **`Notification`** — `notificationId`, `userId`, `title`, `message`, `type`, `isRead`, `relatedTradeId`
6. **`Shipment`** — `shipmentId`, `tradeId`, `buyerId`, `sellerId`, `driverName`, `vehicleNumber`, `status`, `currentLocationLat`, `currentLocationLng`
7. **`SupportTicket`** — `ticketId`, `userId`, `subject`, `description`, `status`, `priority`, `evidenceUrls`, `refundAmount`
8. **`ChatMessage`** — `messageId`, `convoId`, `senderId`, `recipientId`, `text`, `offerPrice`, `batchName`, `timestamp`

---

## 6. Getting Started (Local Setup & Installation)

### Prerequisites
- **Node.js**: v18.0.0 or higher (v20+ recommended).
- **Package Manager**: `npm` (v9+) or `yarn`.
- **Android Development**: Android Studio Iguana / Jellyfish with Android SDK Platform 34 and Java JDK 17.
- **AWS CLI**: Configured with appropriate Amplify Gen 2 permissions.

### 1. Clone Repository
```bash
git clone https://github.com/rahaman1721/pooja-coconut-scan-ai.git
cd pooja-coconut-scan-ai
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Configure Local Environment
Create a `.env` file in the project root:
```env
VITE_APP_ENV=development
VITE_AWS_REGION=ap-south-1
VITE_ENABLE_MOCK_INFERENCE=false
```

### 4. Run Development Server (Web Sandbox)
```bash
npm run dev
```
Open **[http://localhost:5173](http://localhost:5173)** in your browser.

### 5. Build & Sync with Android
```bash
# Build production web bundle
npm run build

# Sync assets and native plugins to Android container
npx cap sync android

# Open project in Android Studio for APK compilation
npx cap open android
```

---

## 👨‍💻 Author, Engineering Scope & Hiring Availability

**Obaidhur Rahaman A** — **Mobile App Developer (Android Production · iOS In Development) · Hybrid Edge AI & Full-Stack Engineer (React 19 · Capacitor 8 · TensorFlow Lite · AWS)**  
**Education:** B.E. ECE (Anna University Regional Campus Madurai) · Diploma CSE · Webflow & UI/UX Certified  
**Languages:** Tamil · English · Hindi  

- **Project Verified Impact (`pooja-coconut-scan-ai`):** Offline-first 3-step AI inspection (Photo + 6s 360° Video + 10s Acoustic Tap Sound) with MobileNetV2 TFLite, NO_COCONUT_DETECTED 0% guard, Cognito 1:1 Email/Mobile PreSignUp Lambda, PhonePe PG v2 billing, hardened AndroidManifest (targetSdk 36), and 32/32 Vitest verification.
- **Career Transition — Immediate Joining (Currently Working):** Seeking a stronger **career growth opportunity** and ready for an **immediate / fast-track transition** across full-time, hybrid, on-site, or remote roles:
  - **Priority 1 (India):** **Chennai · Madurai · Coimbatore · Tamil Nadu · Bengaluru**
  - **Priority 2 (APAC):** **Singapore** *(Open to relocation / remote)*
  - **Priority 3 (GCC):** **Dubai (UAE) · Abu Dhabi · Saudi Arabia (Riyadh / Jeddah / KSA)**

<div align="center">

[![Career Switch](https://img.shields.io/badge/Career_Switch-Immediate_Transition-10B981?style=for-the-badge&logo=checkmarx&logoColor=white)](mailto:rahaman171920@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-rahaman1721.framer.website-6366F1?style=for-the-badge&logo=framer&logoColor=white)](https://rahaman1721.framer.website)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-obaidhur--rahaman--1721z-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/obaidhur-rahaman-1721z)
[![Email](https://img.shields.io/badge/Email-rahaman171920@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:rahaman171920@gmail.com)

<br/>

[![GitHub Profile](https://img.shields.io/badge/Explore_All_Repositories-github.com%2Frahaman1721-0F172A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rahaman1721)

</div>

<!-- Technical & Role Keywords: MobileAppDeveloper, HybridAppDeveloper, Capacitor, React19, TensorFlowLite, EdgeAI, AndroidDeveloper, AWSAmplify, PhonePeUPI, ChennaiJobs, MaduraiJobs, SingaporeJobs, DubaiJobs, SaudiArabiaJobs, ImmediateJoiner -->

<div align="center">
  <sub>Designed, Engineered & Security-Verified by Obaidhur Rahaman A © 2026</sub>
</div>
