# Contributing to Tanishk's AI Bot

Thank you for your interest in contributing to **tanishk_ai_bot**! This project is an open-source, multiplatform Flutter AI voice calling and WhatsApp business assistant supporting Gujarati, Hindi, and English.

By participating in this project, you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md).

## Getting Started

1. **Fork** the repository on GitHub and clone your fork:
   ```bash
   git clone https://github.com/<your-username>/tanishk_ai_bot.git
   cd tanishk_ai_bot
   ```
2. **Install dependencies:**
   ```bash
   flutter pub get
   ```
3. **Create a feature branch:**
   ```bash
   git checkout -b feat/your-feature-name
   ```

## Local Development & Verification

Before opening a pull request, please run static analysis and the test suite:

```bash
flutter analyze
flutter test
```

You can run the app on Chrome or Android:

```bash
# Web (Chrome)
flutter run -d chrome

# Android
flutter run
```

## Security & API Keys

- **Never commit real API keys, tokens, or credentials** (Gemini, Claude, Twilio, Deepgram, or signing keys).
- Use placeholder strings only for sample/default fields in models or tests.
- If you discover a security vulnerability, please follow [SECURITY.md](SECURITY.md) instead of opening a public issue.

## Pull Request Guidelines

- Keep PRs focused on a single bug fix, feature, or documentation improvement.
- Describe what changed and why in the PR description.
- Add or update unit/widget tests under `test/` when changing business logic or UI flows.
- Ensure CI checks pass before requesting review.

## Areas Where Contributions Are Welcome

- Expanding unit and widget test coverage in `test/`
- Migrating stored API credentials in `lib/services/storage_service.dart` to `flutter_secure_storage`
- Improving Gujarati, Hindi, and English language detection and response flows
- Cross-platform build & UI polish across Android, iOS, Web, and Windows
- Documentation, setup guides, and translations
