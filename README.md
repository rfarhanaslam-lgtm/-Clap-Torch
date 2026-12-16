# Clap Torch

A minimal Android app: clap once to turn the phone flashlight on; clap again to turn it off.

## Current MVP scope
- Microphone-based clap peak detection while the app is open and listening.
- Flashlight toggle through Android Camera2 torch mode.
- Manual torch toggle for testing.
- No ads, analytics, account, or network access.

## Build
1. Install Android Studio (latest stable) with Android SDK Platform 35.
2. Open this folder in Android Studio.
3. Let Gradle sync finish.
4. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK output: `app/build/outputs/apk/debug/app-debug.apk`.

## Important limitation
This first MVP listens only while the app is open and the **Start Listening** button is active. It does not listen in the background or while the screen is off. Clap detection sensitivity may need tuning for each phone and environment. Microphone permission is used only for clap detection; audio is processed locally and is not saved or uploaded.
