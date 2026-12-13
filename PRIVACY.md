# Privacy-by-Design & DPDP Act 2023 Alignment

**Pooja Coconut Scan AI** applies data-minimization and edge-first processing Principles aligned with India's **Digital Personal Data Protection Act, 2023 (DPDP Act 2023)**:

## On-Device Multimodal Inference
- **Edge AI Vision (`9.11 MB MobileNetV2 TFLite`):** Coconut photo and 6-second 360° video frame grading execute offline on device hardware without streaming raw camera feeds during inference.
- **Acoustic Tap Analysis (`10s` Capture):** Audio resonance spectral inspection computes ripeness and water-pocket estimates locally via Web Audio APIs.
- **No-Coconut Rejection Guard:** Covered lenses, dark frames, and non-coconut objects are rejected locally before report generation (`score: 0`, `No Coconut Detected`).

## Inspection Media & Lifecycle Retention
- **30-Day S3 Lifecycle Expiry:** Uploaded inspection photo, video, and tap-audio evidence clips stored under S3 `inspections/{identityId}/{reportId}/` automatically expire via lifecycle policy (`ExpireInspectionReportMedia30Days`).
- **Cross-User Data Isolation:** Local state caching (`authStorage`) purges user-specific scans, notifications, chat threads, and order records immediately upon account switch (`purgeIfUserChanged`) or logout.

## Permissions & Transparency
- **Explicit Runtime Permissions:** Camera, microphone, and GPS location requests explain their operational purpose (`PermissionsScreen`) with fallback manual city selection or gallery upload paths.
- **Self-Serve Account Deletion:** Dedicated account-deletion workflow removes cloud Cognito and DynamoDB user profile entries cleanly.
