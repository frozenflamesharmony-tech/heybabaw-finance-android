# HeyBabaw Finance Android

Android WebView wrapper for the HeyBabaw Finance web app. The app loads the bundled `index.html` and connects to the configured Supabase project over HTTPS.

## Build APK in GitHub Actions (no PC/server needed)
1. Create a new GitHub repository named `heybabaw-finance-android`.
2. Upload all files in this folder to the repository root.
3. Open the repository's **Actions** tab and run **Build HeyBabaw Finance APK** (or push to `main`).
4. Open the completed workflow run, download the `HeyBabaw-Finance-APK` artifact, and extract `app-debug.apk` on Android.
5. Install the APK. Android may ask permission to install apps from that browser/file manager.

This is a debug APK for personal testing, not a Play Store release. The app needs internet access for Supabase and online font resources.
