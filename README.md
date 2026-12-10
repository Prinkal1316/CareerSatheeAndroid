# CareerSathee Android Demo — Cloud APK Build

This wraps the supplied CareerSathee student demo (dummy data, local navigation, no backend/API) as an Android app. Android Studio is **not** required on your computer. GitHub Actions builds the APK in the cloud.

## Build the APK (about 5–10 minutes after GitHub starts the job)

1. Download and extract this ZIP on your computer.
2. Sign in to https://github.com (create a free account if needed).
3. Create a new repository, for example `CareerSatheeAndroid`. Public or private is fine.
4. On the repository page choose **Add file → Upload files**. Upload the *contents* of this extracted folder (including `.github`, `www`, `package.json`, and `capacitor.config.json`), then commit to the `main` branch. Make sure the `.github/workflows/build-apk.yml` file is included.
5. Open the repository's **Actions** tab. Select **Build CareerSathee Android APK**. If it has not started automatically, click **Run workflow → Run workflow**.
6. Wait until the workflow has a green check mark. Open that run, scroll to **Artifacts**, and download **CareerSathee-Demo-APK**.
7. Extract the downloaded artifact ZIP. It contains `app-debug.apk`. Send it to your Android phone and tap it to install. If Android asks, allow installation from that source for this APK, then install.

## Demo contents

Welcome / role selection, student registration, dashboard, career guidance, career fields, Computer & IT branches, mentor guidance plan, two-week learning plan, scholarship demo and profile. All information is sample data. No login service or backend is connected.

## Notes

- This produces a debug APK for demonstration, not a Play Store release.
- The GitHub Actions build runs in the cloud; no Android SDK, Android Studio, or local Gradle installation is needed.
- If GitHub Actions fails, open the failed run and share the error log so it can be fixed.
