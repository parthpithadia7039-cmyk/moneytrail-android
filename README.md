# Moneytrail Android starter

This is the first Android packaging scaffold for the supplied Moneytrail HTML file.

- App name: Moneytrail
- Android application ID: `com.moneytrail.app`
- Wrapper: Capacitor
- Web build: Vite
- Original app source is preserved as `index.html`.

## Build locally

Requires Node.js 22, Java 21 and Android SDK:

```bash
npm install
npm run build
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

## Cloud build from a phone

1. Upload this project to a GitHub repository.
2. Open the repository's Actions tab.
3. Select **Build Moneytrail APK**.
4. Tap **Run workflow**.
5. When complete, download the `moneytrail-debug-apk` artifact.

## Important status

This is a packaging scaffold, not a finished cloud-enabled app. The supplied HTML still contains its original local username/password authentication and Claude-specific cloud/AI calls. Those must be migrated and tested before using this APK for real financial data. Supabase credentials are intentionally not embedded in this starter.
