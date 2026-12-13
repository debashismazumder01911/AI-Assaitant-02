# Personal AI Agent — Phase 1 foundation

## Status (honest)
Source written but **not compiled or run** in the authoring environment (no Flutter SDK/device).
Treat it as untested until you complete step 4 below and report any errors.

Implemented in code: email/password + Google auth, per-user Firestore service, rules, themes (light/dark),
EN/বাংলা switch, 6-tab navigation, dashboard reading real Firestore data, working Tasks tab, chat message saving.
NOT implemented: Gemini, voice, TTS, notifications, Gmail/Calendar, Memory & Calendar UIs (placeholders say so).

## 1. Prerequisites
Flutter 3.22+ (flutter doctor clean), Android Studio SDK, Node.js, `npm i -g firebase-tools`,
`dart pub global activate flutterfire_cli`.

## 2. Firebase
1. console.firebase.google.com → create project (Spark/free plan).
2. Authentication → Sign-in method → enable Email/Password and Google.
3. Firestore Database → create (production mode, nearest region).
4. Add Android app, package name = the `--org`+project in setup.sh (default `com.yourname.personal_ai_agent`).
   Add your debug SHA-1: `cd android && ./gradlew signingReport` (needed for Google Sign-in).
5. Download `google-services.json` → `android/app/`.
6. Deploy rules: `firebase login && firebase init firestore` (keep firestore.rules) then `firebase deploy --only firestore:rules`.

## 3. Android config (automatic)
`./setup.sh` (= `tools/bootstrap.sh`) generates `android/` and patches it: INTERNET permission, app name,
`minSdk 23`, Google Services plugin, optional release signing. You do not edit Gradle files by hand.
Put `google-services.json` in `android/app/` BEFORE running it if you want the package name auto-detected
(Firebase package must be `<something>.personal_ai_agent`, default `com.yourname.personal_ai_agent`).

## 4. Run on a phone (with a PC)
Enable Developer options + USB debugging, connect, then: `./setup.sh && flutter run`

## 5. APK
Debug/test: `flutter build apk --debug`
Release: create keystore `keytool -genkey -v -keystore ~/upload.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload`,
add `android/key.properties` + signingConfigs per flutter.dev/to/android-deploy, then `flutter build apk --release --split-per-abi`.
Output: `build/app/outputs/flutter-apk/`. Add your release SHA-1 to Firebase for Google Sign-in.

## 6. Phase 2 plan
1. Cloud Function (free tier: Gemini free API key stored as Functions secret, never in the app) that proxies chat; implement `AiService`.
2. Function calling tools: create_task, create_reminder, add_event writing to Firestore.
3. `speech_to_text` + `flutter_tts` behind the mic button.
4. Memory & Calendar screens.
5. Phase 3: local notifications + workmanager; Phase 4: Gmail/Calendar OAuth.

## 7. Build the APK without a PC (GitHub Actions, free)
1. Create a GitHub repo, upload this project (without `android/`), push to `main`.
2. Repo -> Settings -> Secrets and variables -> Actions -> add `GOOGLE_SERVICES_JSON` (paste the whole file contents).
3. Actions tab -> "Build Android APK" -> Run workflow. After ~8-12 min download artifact `personal-ai-agent-apk`.
4. Copy `app-release.apk` to the phone, allow "install unknown apps", install.
Google Sign-In needs a stable key: create a keystore once (keytool command in section 5), add secrets
`KEYSTORE_BASE64` (`base64 -w0 upload.jks`) and `KEYSTORE_PASSWORD` (alias must be `upload`), then add that key's SHA-1
(`keytool -list -v -keystore upload.jks`) to Firebase. Email/password login works without this.
