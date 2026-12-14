# SereneFlow Android APK

This repository now includes an Android WebView wrapper for the existing SereneFlow HTML app.

## Build in GitHub (recommended)
1. Push this branch or merge it into `main`.
2. Open the repository's **Actions** tab.
3. Select **Build SereneFlow Android APK**.
4. Open the successful workflow run.
5. Download **SereneFlow-debug-apk** under Artifacts.
6. Extract the ZIP; install `app-debug.apk` on your Android phone.

You can also start a build manually with **Actions → Build SereneFlow Android APK → Run workflow**.

## Build locally
Requires JDK 17, Android SDK Platform 35, and Gradle 8.9:
```bash
gradle assembleDebug
```
APK output: `app/build/outputs/apk/debug/app-debug.apk`.

## App details
- Application ID: `com.srvnkumr.sereneflow`
- Minimum Android version: Android 6.0 (API 23)
- Version: 1.0 (debug build)
- Existing HTML/CSS/JavaScript app is loaded from the app's bundled assets.
- JavaScript and DOM storage are enabled so the existing interface and local progress/settings can work.

## Notes
The original web app uses Tailwind CDN, Google Fonts, Lucide icons, and Unsplash images. Those remote resources require an internet connection. This workflow produces a debug APK for testing; a signed release APK/AAB for Play Store publishing requires a release signing key and secure signing configuration.
