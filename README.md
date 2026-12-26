# MoSahay for Android (Android 8 to 16)

## Get the APK with Android Studio
Open this folder, let it sync, then choose Build > Build APK(s).
The file is in app/build/outputs/apk/debug/.

## Or build on GitHub (no computer software needed)
1. Create a repository and upload everything here, including the .github folder.
2. Open Actions > Build APK > Run workflow.
3. Download MoSahay-apk from the finished run, unzip, and install.

## Live tracking
Host the mosahay-tracking server, then set serverUrl=https://your-address in gradle.properties before building.
Left empty, the app runs offline with simulated tracking.
Technicians use https://your-address/tech in Chrome.

## Play Store
The debug APK is for testing only. A release needs your own signing key and an .aab file.
A new debug build may require uninstalling the old one first.
