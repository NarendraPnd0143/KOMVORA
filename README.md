# KOMVORA Android Starter

This is a starter Android project for the KOMVORA livestock app.

## Build APK using GitHub Actions (phone-friendly)
1. Create a GitHub account and a new repository named `KOMVORA`.
2. Upload all files and folders from this project ZIP to the repository root.
3. Open the repository's Actions tab.
4. Select `Build KOMVORA APK` and press `Run workflow`.
5. When the workflow finishes, open the run and download the `KOMVORA-debug-apk` artifact.
6. Extract the downloaded artifact ZIP and install `app-debug.apk` on your Android phone.

Requirements: GitHub account; internet connection for cloud build.
This starter is an initial prototype. Animal registration currently stores one sample record locally; production-ready multi-animal database, robust validation, Telugu/English localization, TMR formulation, backup/sync, and veterinary-reviewed feed recommendations are future development tasks.
