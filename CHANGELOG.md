# Changelog

All notable public releases of Moshu AI are documented here.
本文件记录墨枢 · Moshu AI 的公开版本变更。

## v1.0.0 — 2026-12-07

- Direct messages moved to a fully manual flow: comment leads, outreach tasks, and AI customer-service conversations now generate de-duplicated copy and hand off to the official platform apps; scripted automatic DM sending is disabled in the backend.
- Fixed the QR login window not appearing on machines without Playwright Chromium: the app now detects system Chrome / Microsoft Edge automatically.
- Fixed a false Pro-feature 403 when Plus trial accounts opened the keyword-discovery page; locked tabs now show an upgrade guide.
- Aligned promotional pricing across the client and website.
- Consolidated the V1–V17 feature line: compliance guardrails, scheduled keyword discovery, bulk viral-content cleanup, offline Whisper transcription at zero credit cost, and SHA-256 verified hot updates.

## v1.0.0 initial commercial release — 2026-12-01

- Commercial licensing: Plus / Pro / Max permission matrix with offline Ed25519 activation codes.
- AI credit ledger: credits are deducted before a call and refunded automatically on failure; local offline transcription costs zero credits.
- Compliance guardrails: banned-word and similarity hard blocks, staged account warm-up limits, human-like pacing, and risk-triggered cool-down.
- Online updates: SHA-256 verification, automatic database backup, one-click lossless upgrade.
- Release hardening: native machine-code core modules, compressed frontend, release package free of private keys and test files.
