# Checklist Man — Android (Kotlin + Jetpack Compose)

A native Android Studio project based on the uploaded Persian trading checklist.

## Features
- Persian / RTL interface
- 8 checklist items from the supplied HTML
- Automatic completion percentage and progress bar
- Persistent checkbox state using SharedPreferences
- Four color themes (green, blue, purple, dark)
- Reset all checkmarks with confirmation

## Build
1. Open this folder in Android Studio (Hedgehog or newer recommended).
2. Let Gradle sync and download the Android/Compose dependencies.
3. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. The debug APK will be created at `app/build/outputs/apk/debug/app-debug.apk`.

Requirements: JDK 17, Android SDK 35, Gradle supplied by Android Studio.
