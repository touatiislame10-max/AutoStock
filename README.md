# AutoStock Studio Android project

This is a WebView-based Android wrapper around the French AutoStock Studio inventory app. The app's data is stored locally using browser localStorage within Android WebView. It includes the current HTML UI and its multiple vehicle fitment selector.

## Build a debug APK (Android SDK + Java 17 + Gradle 8.9+)

```bash
gradle assembleDebug
```
The APK output is `app/build/outputs/apk/debug/app-debug.apk`.

## Build with GitHub Actions
1. Create a GitHub repository and upload the contents of this folder.
2. Open **Actions** and run **Build AutoStock APK** (or push to the main branch).
3. Download the `AutoStock-debug-apk` artifact from the completed workflow run. It contains `app-debug.apk`.

The debug APK is for personal installation/testing. A release APK should be signed with a private signing key before distribution.
