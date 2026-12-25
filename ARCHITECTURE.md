# Architecture Overview — pooja-coconut-scan-ai

> **Project:** 🥥 Pooja Coconut Scan AI — Multimodal Edge AI Agricultural Platform  
> **Maintainer:** Obaidhur Rahaman A  
> **Classification:** AgriTech Edge AI Mobile & Enterprise Cloud Showcase & APK Release  
> **Last Verified:** 2026-12-25

## 1. System Structure
- **Repository Footprints:** Organized across top-level directories:
- `.github/` (`workflows/hygiene.yml`)
- `apk/` (`PoojaCoconutScanAI.apk` v1.1.0)
- `assets/` & `docs/`
- **Detected Stack & Libraries:** React 19 · Capacitor 8 · TensorFlow Lite · AWS Amplify Gen 2 (showcase & APK binary distribution)
- **Automation & CI:** Active repository hygiene validation workflow (`.github/workflows/hygiene.yml`)

## 2. Logical Data & Control Flow

```mermaid
flowchart LR
    User["User / Reviewer Client"] --> Surface["Presentation / Entry Layer (pooja-coconut-scan-ai)"]
    Surface --> Core["Core Processing / Static Assets / Domain Rules"]
    Core --> Storage["Persistence / Output Layer"]
```

## 3. Architectural Boundaries & Design Principles
- **Separation of Concerns:** UI views, domain logic, configuration templates, and security documentation live in distinct directories with zero mixed secret material.
- **Configuration Hygiene:** Runtime credentials (where applicable) are excluded via `.gitignore` and injected solely through server/build environment variables—never bundled into tracked source files.
- **Verification Discipline:** Repository changes follow branch-based PR review and automated status checks before landing on `main`.
