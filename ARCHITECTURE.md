# Architecture Overview — pooja-coconut-scan-ai

> **Project:** 🥥 Pooja Coconut Scan AI — Multimodal Edge AI Agricultural Platform  
> **Classification:** AgriTech Edge AI Mobile & Enterprise Cloud Platform  
> **Last Verified:** 2026-12-21

## 1. System Structure
- **Repository Footprints:** `18` tracked files across top-level directories:
- `.github/`
- `apk/`
- `assets/`
- `docs/`
- **Detected Stack & Libraries:** Static HTML/CSS/SVG & Markdown documentation assets
- **Automation & CI:** Planned repository hygiene validation workflow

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
