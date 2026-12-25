# 🤖 Tanishk's AI Bot — Multiplatform App

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Built with Flutter](https://img.shields.io/badge/Built%20with-Flutter-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20Web%20%7C%20Windows-informational)](#direct-click-to-run-links)

Smart AI Voice Calling & WhatsApp Business Assistant for Android, iOS, Web (Chrome), and Windows.

---

## 📥 Direct Click-to-Run Links

| Platform | Direct Action Link | Details |
| :--- | :--- | :--- |
| 📱 **Android Phone** | 👉 **[Click Here to Download Android APK](https://github.com/TanishkSudani/tanishk_ai_bot/raw/main/releases/tanishk_ai_bot_v1.0.apk)** | Direct download & install on Android *(21.3 MB)* |
| 🌐 **Web (Chrome / Browser)** | 👉 **[Click Here to Open & Run in Browser](https://tanishksudani.github.io/tanishk_ai_bot/)** | Instant full-featured web app in any browser |
| 🍏 **iPhone / iOS** | 👉 **[Click Here to Run in your iPhone](https://tanishksudani.github.io/tanishk_ai_bot/)** | Opens in Safari → Tap Share → Add to Home Screen |
| 📦 **iOS Native IPA** | 👉 **[Click Here to Download iOS .IPA Package](https://github.com/TanishkSudani/tanishk_ai_bot/actions)** | Cloud-built native IPA package from GitHub Actions |

---

### 📱 1. Android (APK)
Download the ready-to-install Android Release APK directly on your phone:
- 🚀 **[Click Here to Download Android APK (v1.0.0)](https://github.com/TanishkSudani/tanishk_ai_bot/raw/main/releases/tanishk_ai_bot_v1.0.apk)** *(Size: 21.3 MB)*
- Once downloaded on your Android phone, tap the file and click **Install**.

---

### 🌐 2. Web (Chrome / Edge / Firefox)
Use the app directly in your desktop or mobile browser without any installation:
- 🚀 **[Click Here to Open & Run in Browser](https://tanishksudani.github.io/tanishk_ai_bot/)**
- Or run locally with `flutter run -d chrome --web-port=1000`.

---

### 🍏 3. iPhone / iOS Guide (Complete Step-by-Step)

To run on your iPhone or iPad:
- 🚀 **[Click Here to Run in your iPhone](https://tanishksudani.github.io/tanishk_ai_bot/)**

#### 🔹 Method A: Instant Home Screen App (PWA — Recommended for All iPhone Users)
*No Mac or Apple Developer Account needed. Works on 100% of iPhones:*
1. Open 👉 **[https://tanishksudani.github.io/tanishk_ai_bot/](https://tanishksudani.github.io/tanishk_ai_bot/)** in **Safari** on your iPhone.
2. Tap the **Share** button at the bottom of the screen (square box with an arrow pointing up).
3. Scroll down in the menu and tap **"Add to Home Screen"** (`+`).
4. Tap **"Add"** in the top right corner.
5. **Done!** The **Tanishk AI Bot** app icon will appear directly on your iPhone home screen. When tapped, it opens in full-screen mode like an App Store app with smooth animations, no browser bars, and full functionality!

#### 🔹 Method B: Cloud-Built iOS Package (.IPA from GitHub Actions)
*Built automatically using GitHub's macOS cloud servers:*
1. Go to the [Actions Tab](https://github.com/TanishkSudani/tanishk_ai_bot/actions) in this repository.
2. Click on the latest workflow run: **Flutter Multiplatform Build**.
3. Under the **Artifacts** section at the bottom, download **`ios-ipa-build`**.
4. Extract the ZIP to get `tanishk_ai_bot_ios.ipa`.
5. Sideload onto any iPhone using tools like **AltStore**, **Sideloadly**, or **Apple Configurator**.

#### 🔹 Method C: Running Locally on Mac / Xcode (For Developers)
*If you have a Mac laptop/desktop:*
```bash
git clone https://github.com/TanishkSudani/tanishk_ai_bot.git
cd tanishk_ai_bot
flutter pub get
open ios/Runner.xcworkspace
```
Select your connected iPhone or iOS Simulator in Xcode and press **▶ Run** (or run `flutter run -d ios`).

---

## ✨ Features

- 📞 **Interactive Live AI Voice Calling**: Real-time microphone audio capture, natural conversational responses, and Text-to-Speech (TTS) voice synthesis.
- 🤖 **Google Gemini & Cloud AI**: Direct Gemini 1.5/2.0 Flash reasoning engine with built-in instant multilingual business fallback.
- 🔴 **Live Call Monitoring**: Dynamic frequency audio waveform visualizer synced to speech, live transcripts, mute mic, and call hold controls.
- 💚 **Instant WhatsApp Summaries**: 1-Tap automated dispatch of formatted call summaries & action items to the business owner.
- 🌐 **True Multilingual Intelligence**: Auto-detects caller language (Gujarati ગુજરાતી, Hindi हिन्दी, English).
- 🚀 **Deployment Hub**: Twilio voice webhook connector and live incoming call simulator.
- ⚙️ **AI Settings**: Persistent credentials for Gemini API, Twilio, Anthropic Claude, and Deepgram.

---

## 🛠️ Professional Project Structure

```text
tanishk_ai_bot/
├── .github/
│   ├── ISSUE_TEMPLATE/        ← Bug report & feature request templates
│   ├── workflows/build.yml    ← GitHub Actions CI/CD (Android, Web, iOS)
│   ├── PULL_REQUEST_TEMPLATE.md ← Pull request checklist
│   └── dependabot.yml         ← Automated dependency updates
├── lib/
│   ├── config/                ← Design tokens, colors & system constants
│   │   ├── app_colors.dart    ← High-contrast dark theme & neon gradients
│   │   └── app_constants.dart ← Endpoints, sample data & exports
│   ├── models/                ← Data models with full JSON serialization
│   │   ├── call_model.dart    ← Historical call record model
│   │   ├── call_session_state.dart ← Live call status & caller profiles
│   │   ├── transcript_model.dart   ← Timestamped live speech transcript
│   │   └── ai_settings_model.dart  ← App settings & cloud API credentials
│   ├── services/              ← Core business logic & AI voice services
│   │   ├── ai_service.dart    ← Multilingual Gemini AI & prompt engine
│   │   ├── tts_service.dart   ← Text-to-Speech audio engine
│   │   ├── speech_service.dart← Microphone speech recognition (STT)
│   │   ├── call_session_service.dart ← Live call orchestrator & state machine
│   │   ├── storage_service.dart    ← SharedPreferences call history & settings
│   │   └── whatsapp_service.dart   ← WhatsApp digest deep linking & clipboard
│   ├── widgets/               ← Reusable UI components
│   │   ├── live_waveform.dart ← Dynamic reactive audio visualizer
│   │   ├── live_call_card.dart← Active call monitor widget
│   │   ├── call_list_tile.dart← Polished call list entry with badges
│   │   ├── section_header.dart← Consistent section header component
│   │   └── stat_card.dart     ← Dashboard analytics card
│   ├── screens/               ← Primary application screens
│   │   ├── splash_screen.dart ← Animated branding launch
│   │   ├── home_screen.dart   ← Bottom navigation shell
│   │   ├── dashboard_screen.dart ← Live business metrics & active call card
│   │   ├── live_screen.dart   ← Comprehensive interactive Live AI Call screen
│   │   ├── calls_screen.dart  ← Call history with dynamic storage binding
│   │   ├── chat_screen.dart   ← Call details & transcript review
│   │   ├── deploy_screen.dart ← Twilio webhook config & live simulator
│   │   ├── guide_screen.dart  ← Interactive user guide & tutorials
│   │   └── settings_screen.dart ← AI API credentials & bot identity
│   └── main.dart              ← Application entry point & service bootstrap
├── test/                      ← Automated unit & widget tests
│   ├── call_service_test.dart ← Live call pipeline & multilingual tests
│   └── widget_test.dart       ← App smoke test
├── assets/                    ← Branding assets and icons
├── android/                   ← Production Android runner
├── ios/                       ← Production iOS runner
├── web/                       ← Production Web runner (Chrome)
├── windows/                   ← Windows desktop runner
├── releases/                  ← Compiled release binaries (APK)
├── pubspec.yaml               ← Dependencies & metadata
├── LICENSE                    ← MIT License
├── CONTRIBUTING.md            ← Contributor guidelines
├── CODE_OF_CONDUCT.md         ← Community code of conduct
├── SECURITY.md                ← Security policy & reporting instructions
└── README.md                  ← Comprehensive project documentation
```

---

## 💻 Developer Setup & Running

```bash
# Clone the repository
git clone https://github.com/TanishkSudani/tanishk_ai_bot.git
cd tanishk_ai_bot

# Install Flutter dependencies
flutter pub get

# Run on Chrome
flutter run -d chrome

# Build Android APK
flutter build apk --release
```

---

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) and our [Code of Conduct](CODE_OF_CONDUCT.md) before opening a pull request or issue.

---

## 🔒 Security

Please do not commit real API keys or report vulnerabilities in public issues. See [SECURITY.md](SECURITY.md) for private disclosure instructions.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE) — Copyright (c) 2026 Tanishk Sudani.
