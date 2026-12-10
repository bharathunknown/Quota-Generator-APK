RAILWAY QUOTA GENERATOR — CLOUD APK BUILD

This package contains the Android Studio project plus a GitHub Actions workflow.
You do NOT need Android Studio on your PC or phone to build the APK.

ADD TO YOUR EXISTING GITHUB REPOSITORY
1. Extract this ZIP on your PC.
2. In your existing Quota-Generator GitHub repository, use Add file > Upload files.
3. Upload the complete `railway_quota_android` folder, preserving its folder structure.
   The folder must be at the repository root.
4. Create a new file with this exact path:
   `.github/workflows/build-apk.yml`
5. Paste the build-apk.yml workflow from this ZIP (the file is at
   `.github/workflows/build-apk.yml`) and commit the changes.

RUN THE APK BUILD
1. Open the repository's Actions tab.
2. Select "Build Android APK" from the workflow list.
3. Click "Run workflow", then click the green Run workflow button.
4. Wait for the run to finish with a green check.
5. Open the successful run. Under Artifacts, download
   `Railway-Quota-Generator-APK`.
6. Extract the downloaded artifact ZIP. It contains `app-debug.apk`.
7. Transfer app-debug.apk to your Android phone and open it to install.
   If Android asks, allow installation from that browser/file manager.

APP DETAILS
- Offline use: app HTML/CSS/JavaScript is bundled locally in the APK.
- Minimum Android version: Android 6.0 (API 23).
- Package: com.railway.quotagenerator
- This is a debug APK for personal testing, not a Play Store release.
- First cloud build needs internet access on GitHub's hosted runner.
