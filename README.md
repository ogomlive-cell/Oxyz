# Raphael AI — Lord of Wisdom

Landscape-first Android AI assistant built with Kotlin and Jetpack Compose, inspired by a pure black, deep cosmic green, and sovereign gold geometric magic-circle system aesthetic.

## Features
- **Home Core:** Hardware-accelerated animated golden geometric Raphael magic circle with counter-rotating concentric rings, sacred runes, star lattices, orbiting particles, and a **Reduce Animations** option.
- **Chat & History:** Persistent Room conversation history, TTS reply playback, clipboard copy, and clear provider/error badges.
- **Skills:** Task Planner (with auto-generated steps & priorities), Web Research (OkHttp plain-text extractor), and offline/AI Code Workbench.
- **Memory Vault:** Persistent local memory records with categories, search, and pinning injected into AI context.
- **Offline Tools:** Safe recursive-descent Math evaluator, JSON validator/formatter, SHA-256/SHA-1/Base64 utilities, and unit converter.
- **Files:** Zero-permission Android Storage Access Framework document importer, local text preview, and Send-to-Chat analysis.
- **Voice I/O:** Android `SpeechRecognizer` (STT) and `TextToSpeech` (TTS) integration.
- **Multi-Provider Settings:** Supports Offline Local Engine and user-configured OpenAI-compatible endpoints with **Android Keystore AES-256-GCM** encrypted API keys and live connection testing. *(Built-in Gemini requires Firebase AI Logic, which was declined during setup.)*

## Download Source Code
- **Direct (instant):** Open the repository on GitHub → tap the green **`<> Code`** button → **`Download ZIP`**.
- **Releases:** After pushing to `main`, **`Raphael-AI-source.zip`** is automatically published under **Releases** (~10 seconds).

## Build Locally
1. Extract `Raphael-AI-source.zip` and open the folder in Android Studio (JDK 21, Android SDK 37.0 / Build-Tools 37.0.0).
2. Run:
   ```bash
   ./gradlew :app:assembleDebug
   ```
3. Output APK: `app/build/outputs/apk/debug/app-debug.apk`
