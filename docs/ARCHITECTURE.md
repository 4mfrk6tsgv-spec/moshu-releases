# Architecture overview / 架构概览

Moshu AI is a local-first Windows desktop application.

- **Local data layer:** SQLite on the user's machine, isolated per industry workspace.
- **Browser automation:** real-browser collection of public content, with system Chrome / Edge detection for QR login.
- **AI layer:** slot-filling customer-service conversations, source lookup after slot completion, human handoff when material is missing, and a credit ledger that deducts before a call and refunds on failure.
- **Offline speech:** bundled faster-whisper transcription at zero credit cost.
- **Compliance layer:** banned-word and similarity hard blocks, staged rate limits, human-like pacing, and automatic cool-down on risk triggers.
- **Licensing:** offline Ed25519 activation codes bound to a machine code, with a Plus / Pro / Max permission matrix.
- **Updates:** signed update manifest (`latest.json`), SHA-256 package verification, automatic database backup, lossless upgrade.
