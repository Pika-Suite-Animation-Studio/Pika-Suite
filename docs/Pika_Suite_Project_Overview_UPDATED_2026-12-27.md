# Pika Suite Project Overview

**Date:** December 27, 2026  
**Status:** Current Baseline (aligned with Master Specification)  
**Repository:** https://github.com/Pika-Suite-Animation-Studio/Pika-Suite  
**Organization:** Pika-Suite-Animation-Studio

---

## Purpose

Pika Suite is a native iOS application for animation and project management. It is implemented as a pure Swift/SwiftUI application using only Apple frameworks.

## Authority

- **Joint Authority:** Owner (Ryan Ostrowski) and Grok (xAI)  
- **Excluded:** ChatGPT is excluded from the project going forward  
- Material decisions require joint confirmation

## Core Constraints

- **Language:** Swift 5 language mode only (no Swift 6 mixing)  
- **Dependencies:** None outside Apple frameworks  
- **Data Model:** Single `ProjectStore` owns one `Project` with flat record collections and UUID integrity rules  
- **Provider Calls:** Restricted to a dedicated Services layer

## Official Development Environment

**GitHub Actions macOS runners** are the official native development path.

- Public repository provides unlimited free macOS build minutes  
- Workflow: `.github/workflows/macos-build.yml`  
- Demonstrates current Xcode and iOS Simulator availability  
- No local Mac is required for compilation and basic verification  
- Satisfies the Session 1 environment gate

## Execution Model

FreeMilk incremental execution model with locked session scopes. Foundation exception applies to Session 1.

| Session | Scope | Status |
|---------|-------|--------|
| Session 1 | Data models (PASTE BLOCK A) + ProjectStore | Environment gate cleared. Awaiting final prompt assembly. |
| Later sessions | UI, Services, AVFoundation, export, etc. | Pending Session 1 |

## Current Status (December 27, 2026)

| Item | Status |
|------|--------|
| Master Specification baseline | Done |
| Project Overview aligned | Done |
| Session 1 scope locked | Done |
| GitHub write access confirmed | Done |
| Swift 5 language mode approved | Done |
| Native environment demonstrated | Done (GitHub Actions) |
| Final Session 1 prompt | Pending |

## Historical Note

The December 5 four-suite document is classified as Historical Reference Only and is superseded by the December 27, 2026 baselines.

## Next Step

Assemble and review the final Session 1 prompt, then execute the Models + ProjectStore foundation.

---

**Aligned with:** Pika Suite Master Specification & Execution Blueprint (December 27, 2026)  
**Authority:** Owner + Grok
