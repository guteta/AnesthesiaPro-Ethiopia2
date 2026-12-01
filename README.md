# AnesthesiaPro Ethiopia — PWA + Android cloud build (v1.1.3)

This is the **repository-root project**. Upload the contents of this folder directly to the root of your GitHub repository. Do not upload the enclosing folder as one nested directory.

## Repository layout
- `www/` — installable PWA source and offline service worker
- `android/` — Android WebView wrapper and bundled offline web assets
- `.github/workflows/android-apk.yml` — GitHub Actions cloud APK build

## Build an Android test APK (no Android Studio required)
1. In GitHub, open your AnesthesiaPro repository.
2. Ensure the repository root visibly contains `android`, `www`, `.github`, and this `README.md`.
3. Open **Actions** and enable workflows if GitHub asks.
4. Select **Build AnesthesiaPro Ethiopia APK** → **Run workflow** → **Run workflow**.
5. Open the workflow run. Wait for all steps to pass.
6. Under **Artifacts**, download `AnesthesiaPro-Ethiopia-debug-apk` and extract it. The `app-debug.apk` inside is a test build.
7. Transfer `app-debug.apk` to the Android phone, allow installation from that source when prompted, and install.

A push changing files under `android/` or the workflow file also triggers the build.

## Deploy the PWA
Deploy the **contents of `www/`** to the Netlify publish directory. `index.html` must be at the site root and the site must use HTTPS. Test installation and offline behavior after opening the site once online.

## Android configuration
- Application ID: `et.anesthesiapro.app`
- Version name: `1.1.1` (version code 3; retained to avoid changing package identity during this repair)
- Minimum Android: API 23
- Compile/target SDK: 35
- Build: Gradle 8.9, Android Gradle Plugin 8.7.3, JDK 17

## Important scope and safety
This package creates a **debug/test APK**, not a signed production release. No release keystore is included. Keep signing credentials private and use the same signing key for future updates.

The app is an educational prototype, not a validated clinical decision-support system. Drug references, dose values, emergency algorithms, local Ethiopian protocols, citations and review dates require independent review and approval by qualified anesthesia clinicians and institutional governance before clinical deployment. Calculators perform arithmetic only on clinician-entered values; independently verify every input and result. Do not use the app as the sole basis for patient care or enter patient-identifiable information.

The account screen is a local demo profile, not secure authentication. There is no cloud account system, synchronization, patient-record storage or audit trail.
