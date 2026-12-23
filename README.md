# Wazaif Plus

Wazaif Plus is packaged as an Android application with Capacitor.

## Build APK

1. Push changes to the `main` branch, or run the workflow manually from **Actions**.
2. Open the **Build Wazaif Plus Android APK** workflow.
3. When the run succeeds, open its run summary and download the `wazaif-plus-debug-apk` artifact.

## Project layout

- `index.html` — original Wazaif Plus app source.
- `capacitor.config.json` — Capacitor application configuration.
- `scripts/copy-web.js` — copies the web app into Capacitor's `www` directory.
- `.github/workflows/android-build.yml` — builds a debug APK on GitHub Actions.

The Android project is generated during the workflow, so generated Gradle files are not maintained separately in this repository.

This workflow creates a **debug APK**, not a Play Store release-signed APK. Keep any signing keys and passwords private; never commit them to this repository.
