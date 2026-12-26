# ULTRON — Android Studio starter project

**Creator attribution:** Deepak Madnani Amit Kumar  
**Subtitle:** deeak as Ultron  
**Creator brand:** DEEPLIT (shown in About only)  
**Platform:** Android 8.0+ (API 26+)  
**Stack:** Kotlin, Jetpack Compose, Material 3

## Included
- Dark crimson/black Compose interface with Home, Activity, Settings and About tabs.
- Custom ULTRON launcher artwork.
- Creator attribution and DEEPLIT brand placement in About.
- Basic device speech-recognition handoff with runtime microphone permission.
- Assistant mode selector UI and sensitive-action confirmation preference UI.
- Android manifest, Gradle configuration and app resources.

## Important implementation status
This is a **starter application project**, not yet the complete autonomous assistant described in the larger blueprint. The current build does not yet implement cloud model requests, persistent encrypted API-key storage, accessibility automation, notification reading, background wake-word listening, a durable action log, or a production backend. Those features require separate implementation, device testing, privacy disclosures, and permission flows. The app does not claim to perform them yet.

The contact email is intentionally a placeholder (`ADD_VERIFIED_CONTACT_EMAIL`). Replace it with an email address you own before release. Do not publish the placeholder.

## Build
1. Open this folder in Android Studio (Hedgehog or newer recommended).
2. Install Android SDK Platform 35 and Android SDK Build Tools through SDK Manager.
3. Use JDK 17.
4. Sync Gradle.
5. Run the `app` configuration on an Android 8.0+ device or emulator.
6. For a release APK: **Build → Generate Signed Bundle / APK → APK** and sign with your own release key.

## App identity
- Application ID: `com.deepak.ultron`
- Version: `1.0.0`
- Minimum SDK: 26
- Target SDK: 34

## Privacy and permissions
Microphone access is requested only when the user taps the voice button. The speech-recognition intent is handled by an available device speech service. No always-on microphone or background recording is implemented in this starter.
