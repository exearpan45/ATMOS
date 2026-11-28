# ATMOS Android build

ATMOS uses Capacitor to package the existing React + Vite app as an Android application.

## App identity

- Display name: ATMOS
- Android application ID: `com.arpangoswami.atmos`
- Native bridge: Capacitor 8
- Web output: `dist/`

## Cloud APK build

The GitHub Actions workflow at `.github/workflows/android-apk.yml` builds a debug APK on GitHub-hosted Linux runners. No Android SDK or Android Studio installation is needed on the development laptop.

1. Push this branch to GitHub.
2. Open the repository's **Actions** tab.
3. Select **ATMOS Android APK** and run it, or wait for a matching push build.
4. Open the completed workflow run and download the `ATMOS-Android-debug` artifact.

The first cloud run downloads npm and Android/Gradle dependencies. This happens on GitHub's runner, not over the laptop's mobile-data connection.

## Local build (optional)

Requires Node.js 22+, Android Studio and an Android SDK installation.

```bash
npm install
npm run android:debug
```

The debug APK is written to:

`android/app/build/outputs/apk/debug/app-debug.apk`

## Release signing

The workflow intentionally produces an installable debug APK. A distributable release APK/AAB must be signed with a private upload/release key. Keep signing credentials in GitHub Actions secrets; never commit keystores or passwords.

## Native capabilities

Capabilities are added incrementally and must be tested on a physical Android device. GPS permission is requested only when the user chooses current-location detection. Weather data still comes from the existing public data providers and requires internet access; cached weather is available only to the extent supported by the existing app.
