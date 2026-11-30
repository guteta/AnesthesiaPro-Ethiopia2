# AnesthesiaPro Ethiopia — Android APK + PWA source (v1.1.1)

This package contains the expanded educational web application and its Android Studio WebView wrapper.

## Current Android project
- Android application ID: `et.anesthesiapro.app`
- Version: `1.1.1` (versionCode 3)
- Minimum Android: API 23 (Android 6.0)
- Compile/target SDK: 35
- Bundled web assets: `android/app/src/main/assets/www/`
- Launcher icons: `android/app/src/main/res/mipmap-*`
- Full-screen immersive display and hardware Back navigation
- External HTTP(S) links are handed to the device browser; unsupported URL schemes are blocked
- WebView file-origin cross-access is disabled; mixed content is blocked; Safe Browsing is enabled where supported
- App content is bundled, so the core educational interface opens without an internet connection

## Build the APK with Android Studio (recommended)
1. On a computer, install the latest stable Android Studio.
2. Extract this ZIP to a normal writable folder, for example `Documents/AnesthesiaPro_Ethiopia`.
3. Open Android Studio → **Open** → select the extracted `android` folder (not `www`, and not the ZIP file).
4. If Android Studio asks to trust the project, choose **Trust Project**. Allow Gradle sync to finish.
5. In **Tools → SDK Manager**, install Android SDK Platform 35 and a compatible Android SDK Build-Tools version if prompted.
6. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
7. Wait for the build-completed notification and choose **Locate**. The debug APK is normally at:
   `android/app/build/outputs/apk/debug/app-debug.apk`
8. Transfer the APK to an Android phone, open it, and permit installation from that file manager/browser if Android asks. Install and test it.

## If Gradle sync fails
- Confirm internet access on the computer; first sync downloads Gradle and Android Gradle Plugin dependencies.
- Use the Gradle JDK bundled with Android Studio (JDK 17 or compatible; Android Studio may recommend its embedded JDK).
- Install SDK Platform 35 in SDK Manager.
- Read the first red error in the **Build** window; do not repeatedly change random Gradle versions.
- This archive does not include a Gradle wrapper JAR. Android Studio can import the project and use its Gradle integration. If it asks to create/configure Gradle files, accept its recommended compatible Gradle 8.x version for Android Gradle Plugin 8.7.3.

## PWA deployment
1. Upload the **contents** of the `www` folder to Netlify, not the parent directory.
2. Confirm `index.html` is at the site root and the site uses HTTPS.
3. On Android Chrome, open the site and choose **Install app** or **Add to Home screen**.
4. Open once while online, then test airplane mode. Service-worker caching works on HTTPS; the Android APK instead loads its bundled local assets.

## Test before sharing
- Launch with airplane mode enabled; confirm all bundled screens load.
- Navigate through every tab and use Back navigation.
- Test calculators with valid, invalid, zero, negative, and boundary inputs.
- Test on the smallest and largest available phone screens.
- Re-enable internet and test external links.
- Confirm no patient-identifiable information is entered or stored.

## Clinical and release limitations
This is an educational prototype, not a validated clinical decision-support system. It must not be used as the sole basis for patient care. Drug references, emergency algorithms, local Ethiopian protocols, citations, source editions and review dates require review and approval by qualified anesthesia clinicians and institutional governance before clinical deployment. Dose arithmetic requires independently verified inputs and a second check. Airway estimates are teaching aids only.

There is no secure login, cloud synchronization, patient record storage, analytics, or clinical audit trail. Do not enter patient-identifiable or confidential patient information. Accessibility, cybersecurity, device compatibility, clinical validation and usability testing remain necessary before public release.

## Signed release
The debug APK is for testing. For distribution, use **Build → Generate Signed Bundle / APK**, create a release signing key, and store the keystore and passwords securely. Never send the keystore or passwords with the APK. Keep the same signing key for future app updates.
