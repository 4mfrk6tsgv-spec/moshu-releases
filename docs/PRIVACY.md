# Privacy notes / 隐私说明

Moshu AI is designed local-first:

- Business data (accounts, keywords, lead pools, scripts, conversations) is stored in a local SQLite database on the user's computer.
- Speech-to-text with the bundled faster-whisper model runs on-device.
- Licensing uses offline Ed25519 activation codes bound to a machine code; no always-online license server is required to run the desktop app.
- AI features that call external models or web search send only the content needed for that request, and AI-credit usage is recorded in a transparent ledger with automatic refunds on failure.

Users remain responsible for following the rules of each platform they operate on and for handling personal data lawfully.
