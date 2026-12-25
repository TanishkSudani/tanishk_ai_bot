# Security Policy

## Supported Versions

| Version | Supported |
| :--- | :--- |
| `1.0.x` (`main`) | Yes |

## Reporting a Vulnerability

If you discover a security vulnerability or accidentally exposed credential, **please do not open a public GitHub issue**.

Instead, report it privately via [GitHub Security Advisories](https://github.com/TanishkSudani/tanishk_ai_bot/security/advisories/new) on this repository with:

1. A clear description of the issue and its potential impact.
2. Steps to reproduce or proof-of-concept details.
3. Any suggested fix or mitigation (optional).

You can expect an initial response as soon as possible, and we will work to triage and patch confirmed issues promptly.

## API Keys & Credential Handling

- This repository ships with **dummy placeholder values only** in default settings (`lib/models/ai_settings_model.dart` and `lib/services/storage_service.dart`). No live API keys are committed to source control.
- Contributors must never commit real Gemini, Anthropic Claude, Twilio, Deepgram, or signing credentials.
- **Known hardening item:** User-entered API credentials are currently stored locally using `SharedPreferences`. Migrating sensitive credential fields to `flutter_secure_storage` (already listed in `pubspec.yaml`) is planned as a security improvement.
