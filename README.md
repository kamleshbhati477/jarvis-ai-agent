# Jarvis AI Agent 🤖📱

A Kotlin-based Android voice assistant that runs on Android 10+ and supports Hindi + English. It uses Speech-to-Text, Text-to-Speech, offline command handling, and Gemini for online AI responses.

## ✅ Features
- Voice input (STT) + voice reply (TTS)
- Wake word: "Hello Assistant" / "Hey Jarvis" (basic text match)
- Hindi + English support
- Offline command handling (open apps, calls, messages, settings)
- Online AI responses via **Gemini API**
- Notification reading (optional, via Notification Access)
- Foreground service for background listening (opt‑in)
- Simple UI with large mic button + dark mode

## 🔧 Requirements
- **Android Studio**
- **Android 10 (API 29) or higher**
- Gemini API key

## 🔑 API Key Setup (Gemini)
1. Create a Gemini API key.
2. Add this line to your **local.properties** (not committed):
   GEMINI_API_KEY=YOUR_KEY_HERE

The app reads this from `BuildConfig.GEMINI_API_KEY`.

## ▶️ Run
Open in Android Studio → Sync Gradle → Run on device.

## 🔐 Permissions Used
- RECORD_AUDIO
- INTERNET
- FOREGROUND_SERVICE
- POST_NOTIFICATIONS (Android 13+)
- READ_CONTACTS / CALL_PHONE / SEND_SMS
- BIND_NOTIFICATION_LISTENER_SERVICE (for notification access)

## 🧪 Offline Commands Examples
- "open YouTube"
- "call 9876543210"
- "message 9876543210 hello"
- "wifi settings"

## ⚠️ Notes
Some system‑level actions (WiFi/Bluetooth toggle) open the settings screen instead, due to Android restrictions.

---
Made by Kamlesh Bhati