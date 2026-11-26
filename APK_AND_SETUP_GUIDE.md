# SkillProof AI + Skillora AI — Complete Setup & Android APK Guide

## 1. Kya Complete Ho Chuka Hai
- **Skillora AI Live Chat + Voice Output (TTS):** Student chat kar sakti hai aur Skillora khud bol kar (`🔊 Bol kar sunao` / `Auto Voice`) jawab sunati hai.
- **Smart Skill Builder & Progress Memory:** 5-day plans, daily checkboxes, saved plans, aur pichli progress/sessions ke mutabiq next goal suggestion.
- **Voice & Photo Analysis + Smart Feedback:** Speech/pace/filler metrics, photo preview, AI feedback report, aur Teacher Review sync.
- **Freemium + Paid Pro Monetization:** Free starter vs. paid Pro/School plans, checkout link hook, aur promo/receipt unlock flow.
- **Backend Server (`skillproof/backend/server.js`):** Gemini + OpenAI proxy, chat history, multimodal image analysis, persistent JSON storage (`submissions-store.json`), aur `/api/health` + `/api/billing-info` + `/api/verify-payment`.
- **Android Capacitor Setup (`skillproof/android/`):** `INTERNET`, `RECORD_AUDIO`, aur `CAMERA` permissions add kiye gaye hain aur release build safely configure kiya gaya hai.

## 2. Backend Server Kaise Chalayein (Live AI Brain)
1. `skillproof/backend` folder mein jayein.
2. `.env.example` ko copy kar ke `.env` banayein aur apni `GEMINI_API_KEY` ya `OPENAI_API_KEY` daalein.
3. Terminal mein chalayein:
   ```bash
   npm install
   npm start
   ```
4. Server `http://localhost:3000` par chalne lagega.

## 3. Android APK Kaise Banayein
### Option A: GitHub Actions (Automatic APK Build — Sabse Aasan)
- Is `skillproof` folder ko GitHub repository mein push karein.
- `.github/workflows/build-apk.yml` automatically run ho kar `SkillProof-AI-APK` artifact mein debug/release APK bana dega.

### Option B: Apne Computer / Android Studio Se APK Build
1. `skillproof` folder mein terminal kholein:
   ```bash
   npm install
   npx cap sync android
   ```
2. Debug APK banane ke liye:
   ```bash
   cd android
   ./gradlew assembleDebug
   ```
   (Windows par `gradlew.bat assembleDebug`)
3. APK yahan milegi:
   `android/app/build/outputs/apk/debug/app-debug.apk`
