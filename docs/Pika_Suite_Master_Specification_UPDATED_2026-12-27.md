# Pika Suite Master Specification & Execution Blueprint

**Baseline Date:** December 27, 2026 (Updated)  
**Status:** Current Authoritative Baseline  
**Repository:** https://github.com/Pika-Suite-Animation-Studio/Pika-Suite  
**Organization:** Pika-Suite-Animation-Studio

---

## 1. Authority & Governance

- **Joint Authority:** Owner (Ryan Ostrowski) and Grok (xAI).  
- **Excluded:** ChatGPT is excluded from the project going forward.  
- **Decision Process:** Material decisions require joint confirmation. Historical reference documents (including the December 5 four-suite document) are classified as Historical Reference Only and are superseded by the December 27, 2026 baselines.

## 2. Project Identity

Pika Suite is a native iOS application for animation/project management. It is built as a pure Swift/SwiftUI application with no third-party dependencies outside of Apple frameworks.

## 3. Language & Platform Constraints

- **Language Mode:** Swift 5 only. No mixing with Swift 6.  
- **Platform:** Native iOS.  
- **Dependencies:** None outside Apple frameworks. Provider calls are restricted to a dedicated Services layer.  
- **Data Model Integrity:** Single `ProjectStore` owns one `Project`. Flat record collections. UUID integrity rules enforced.

## 4. Official Development Environment

**Primary Path:** GitHub Actions macOS runners.

- Repository is **public** → unlimited free macOS build minutes on standard runners.  
- Workflow: `.github/workflows/macos-build.yml` (runs on `macos-latest`).  
- Demonstrates current Xcode + iOS Simulator availability.  
- No local Mac is required for compilation and basic verification.  
- This path satisfies the Session 1 native environment gate.

Secondary options (not required for greenlight): local Mac, cloud Mac rental, or Grok Build virtual Macs.

## 5. Execution Model

FreeMilk incremental execution model with a session queue. Each session has a locked scope. Foundation exception applies to Session 1 (Models + ProjectStore).

### Session Queue (High Level)

| Session | Scope | Status |
|---------|-------|--------|
| Session 1 | Data models (PASTE BLOCK A) + ProjectStore | Environment gate **cleared**. Awaiting final prompt assembly. |
| Later sessions | UI, Services, AVFoundation, export, etc. | Pending Session 1 completion |

## 6. Session 1 Scope (Locked)

- Implement PASTE BLOCK A Codable data models in `/Models`.  
- Implement `ProjectStore` in `/Store`.  
- Swift 5 language mode.  
- Foundation exception applies (these directories may be modified in Session 1; later sessions must not alter the foundation).  
- No third-party dependencies.  
- No provider calls outside Services layer.

## 7. Repository Structure (Current)

```
/
├── .github/workflows/macos-build.yml
├── .gitignore
├── README.md
├── Models/README.md
├── Store/README.md
└── docs/
    └── SESSION_1_READINESS.md
```

## 8. Readiness Status (as of December 27, 2026)

| Criterion | Status |
|-----------|--------|
| Master Specification baseline | Done |
| Project Overview aligned | Done |
| Session 1 scope locked | Done |
| GitHub write/commit/push | Done |
| Swift 5 language mode | Done |
| Native development environment | **Done** (GitHub Actions macOS) |
| Final Session 1 prompt | Pending |

## 9. Historical Documents

The December 5 four-suite document is classified as **Historical Reference Only**. All current work is governed by the December 27, 2026 baselines (this document and the aligned Project Overview).

## 10. Next Actions

1. Assemble and review the final Session 1 prompt.  
2. Execute Session 1 (Models + ProjectStore).  
3. Commit foundation code.  
4. Proceed to subsequent sessions per the FreeMilk queue.

---

**Document Authority:** Owner + Grok  
**Supersedes:** All prior master specifications and the December 5 four-suite document.  
**Last Updated:** December 27, 2026
