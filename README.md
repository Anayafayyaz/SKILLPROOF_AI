# SkillProof AI — Upgrade Edition 1.1.0

This archive is an Android project built with **Capacitor + HTML/CSS/JavaScript**. It is not a Flutter source project. The app's editable web interface is in `www/index.html`.

## Upgrade changes
- Removed Virtual Wallet and Daily Reminder from the student navigation.
- Merged Growth Hub ideas into Progress Report; moved quiz/practice learning into the focused learning experience.
- Added **Skill Builder** paths for computer confidence, coding logic, maths confidence, and reading/communication, with lessons, checks, and on-device progress.
- Added **Skillora AI Mentor** task prompts, time limits, optional speech-to-text where supported, optional photo attachment, and a local practice report.
- Improved **Innovation Lab** with an idea-feedback checklist.
- Improved Progress Report with Skillora, Skill Builder, and Innovation Lab activity counts.
- Kept Future Job Simulator and Real-Life Problem Solver with their existing local practice feedback and saved history.
- Increased Android version to 1.1.0 / versionCode 2.

## Important AI status
This is an **interactive prototype**, not a production AI product yet. Skillora, Innovation Coach, and Career feedback currently use built-in prompts and rule-based checks in the app. Speech-to-text depends on browser/WebView support. A selected photo is attached locally but is not analysed. No voice, image, or text submission is sent to an AI model or teacher.

To make the features genuinely AI-powered, the next engineering stage needs a secure backend/API integration, authentication and consent controls, and testing. Do not put a private AI API key inside `www/index.html` or the Android app.

## Build a debug APK
Requirements: Node.js, npm, JDK 17, Android SDK.

```bash
npm install
npx cap sync android
cd android
./gradlew assembleDebug
```

Debug APK output: `android/app/build/outputs/apk/debug/app-debug.apk`.

## Build a release APK
Release signing credentials are **not included** in this archive. Configure your own private signing keystore and `android/keystore.properties` before building a release APK. Never upload keystores, passwords, API keys, or real student records to a public repository.

## Data and privacy
The prototype stores demo account and learning data locally in the browser/WebView on the device. It does not currently use a central school database, teacher authentication, or cloud sync. Avoid using real sensitive student information in this demo.


## Upgrade Edition 1.2.0 — Skillora AI starter
- Clearly labels Skillora as a prototype until a secure AI service is connected.
- Shows voice, camera and AI connection status so demo users know what works today.
- Keeps the existing Skill Builder, timed practice, photo attachment and local practice report.
- No private AI API key is included in this app. A secure backend and adult-managed service setup are required for live AI features.
