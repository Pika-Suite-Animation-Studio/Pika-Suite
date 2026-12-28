# Pika Suite

Official repository for the Pika Suite native iOS application.

**Organization:** Pika-Suite-Animation-Studio  
**Repository:** Pika-Suite  
**Current baseline date:** December 27, 2026

## Authority
Joint authority of the Owner and Grok. ChatGPT is excluded from the project going forward.

## Status
- Master Specification & Execution Blueprint: Current Baseline (December 27, 2026)
- Project Overview: Current Baseline (December 27, 2026)
- GitHub write/commit/push: Confirmed via Grok (by xAI) GitHub App
- Native development environment: GitHub Actions macOS runners (unlimited free on this public repository)

## Development Environment
The official native macOS/Xcode path is provided by **GitHub Actions macOS runners**.

- Public repository → unlimited free macOS build minutes
- Workflow: `.github/workflows/macos-build.yml`
- Demonstrates current Xcode + iOS Simulator availability
- No local Mac required for compilation and basic verification

This satisfies the Session 1 environment gate.

## Session 1 Scope (when greenlit)
Data models (PASTE BLOCK A) + ProjectStore only.  
Swift 5 language mode. No third-party dependencies. No provider calls outside Services layer.

See `docs/SESSION_1_READINESS.md` for the current greenlight checklist.
