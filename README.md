# SOULSYNC Android project

Premium dark-and-pink starter Android app for a private couples space.

## Build APK with GitHub Actions
1. Upload the **contents** of this folder to the root of a GitHub repository, preserving all folders (especially `app/` and `.github/workflows/`).
2. Open the repository's **Actions** tab.
3. Select **Build Android APK** and run the workflow, or push to `main`.
4. When the run succeeds, open the run and download the `SOULSYNC-debug-APK` artifact.

## Important
This starter project builds an Android WebView shell and a local-only starter screen. Firebase Authentication, Firestore chat/memories, Storage uploads, couple linking, and production security rules are **not configured or enabled**. The included Firebase rules deny all access by default. Do not publish permissive rules or store private couple data until authentication and membership checks have been implemented and tested.

## Toolchain
- Android Gradle Plugin 8.7.3
- Gradle 8.9
- Java 17
- compileSdk 35 / minSdk 23
