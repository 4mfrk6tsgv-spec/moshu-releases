# 墨枢 · Moshu AI

**Local-first AI customer-acquisition workspace for Windows.**
**本机运行的 AI 获客工作台（Windows 桌面版）。**

Moshu AI brings account management, keyword discovery, lead grading, AI customer-service conversations, and short-video teardown into one local desktop application. Business data stays in a local SQLite database instead of being uploaded to a cloud workspace.

墨枢把账号管理、关键词采集、意向分级、AI 客服多轮追问与爆款素材拆解收进一台本机电脑。业务数据只落本机 SQLite，不上传云端工作区。

## Download / 下载

- Latest release: **v1.0.0** (2026-12-07)
- Windows package: [MoshuAI_v1.0.0.zip](https://api.moshi.xin/v1/downloads/MoshuAI_v1.0.0.zip) (85.44 MB)
- Update manifest: [latest.json](https://moshu.moshi.xin/latest.json)
- Website: [moshu.moshi.xin](https://moshu.moshi.xin/)

Verify the download before installing (PowerShell):

```powershell
Get-FileHash .\MoshuAI_v1.0.0.zip -Algorithm SHA256
```

Expected SHA-256:

```text
19bef8e16d181b2d104152e7e2c41d3b69c93e15d774872efaa89b2bf63eeaa4
```

See [docs/INSTALL.md](docs/INSTALL.md) for installation and activation notes.

## Features / 核心功能

- **Multi-industry workspaces** — accounts, keywords, lead pools, and scripts are isolated per industry.
- **Keyword discovery and deduplication** — collects public content through a real browser, deduplicates over a 7-day window, and grades leads A / B / C by intent.
- **AI customer-service follow-up** — asks for required slots conversationally, looks up sources only after the slots are complete, and hands off to a human instead of inventing answers when material is missing.
- **Viral-content radar** — ranks content by engagement and freshness, transcribes it locally, and supports segment-by-segment rewrite.
- **Shot-by-shot storyboard** — produces production-ready storyboard scripts and asset lists with a locked character appearance.
- **Compliance guardrails** — banned-word and similarity checks, rate limits, human-like pacing, and an automatic cool-down when risk controls trigger.
- **Offline transcription** — local faster-whisper speech-to-text runs on-device at zero AI-credit cost.
- **Offline licensing and updates** — Ed25519 offline activation bound to the machine code; updates are SHA-256 verified with automatic database backup.

## Platforms / 支持平台

Douyin, Xiaohongshu, Kuaishou, and WeChat Channels workflows are covered by the desktop application. Always follow each platform's rules and keep outreach frequency reasonable.

## Repository scope / 仓库说明

This repository hosts Moshu AI's public documentation, release notes, update history, and issue tracking. The Moshu AI desktop application itself is commercial software distributed as a Windows package; its source code is not included in this repository.

本仓库用于公开文档、发布说明、更新日志与问题跟踪。墨枢桌面应用为商业软件，以 Windows 安装包形式分发，源码不在本仓库内。

Documentation fixes and issue reports are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## Support / 支持

- Bug reports and feature requests: [GitHub Issues](https://github.com/4mfrk6tsgv-spec/moshu-releases/issues)
- Security reports: see [SECURITY.md](SECURITY.md)
- Changelog: [CHANGELOG.md](CHANGELOG.md)
- Roadmap themes: [ROADMAP.md](ROADMAP.md)
- Privacy notes: [docs/PRIVACY.md](docs/PRIVACY.md)
