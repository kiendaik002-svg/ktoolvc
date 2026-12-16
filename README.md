# KTOOL Android 32-bit (source project)

- App target ABI: `armeabi-v7a` (32-bit ARM).
- No ADB / no Wireless debugging.
- Uses Android Accessibility Service for TikTok screen interaction.
- Minimum Android: 6.0 (API 23), target API 28.

## Build
Open this folder in Android Studio, install Android SDK Platform 35 and Android Gradle Plugin dependencies, then Build > Build Bundle(s) / APK(s) > Build APK(s).

## First run
1. Install APK.
2. Open KTOOL > BẬT TRỢ NĂNG.
3. Enable KTOOL in Android Accessibility settings.
4. Enter TTC access token and optional nick, then Start.
5. TikTok must already be installed and signed in.

## Important
This is a starter port of the supplied Python workflow, not a verified production build. TTC response formats can differ by account/server; validate with a test account and small number of jobs first. Accessibility automation may be affected by TikTok UI changes. The app cannot bypass Android's accessibility permission prompt. Do not share your access token.
