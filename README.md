# EyeNav
# Eyenav

*A mobile assistive navigation app for safer, more independent travel.*


> **Graduation Project — Grade A+**
>
> Eyenav is a smart, accessible mobile application that supports visually impaired users with real‑time object detection, instant audio guidance, quick contacts, and saved locations for one‑tap navigation. Built with **Flutter** and **Firebase**, designed with accessibility first.

---

##  Features

* **Real‑time Object Detection**: On‑device or cloud‑assisted detection with spoken labels.
* **Instant Audio Guidance**: Clear text‑to‑speech prompts throughout the app.
* **Quick Contacts**: Save trusted contacts and call or send SMS instantly from anywhere in the app.
* **Saved Locations**: Bookmark frequent destinations and start navigation with one tap.
* **Privacy‑first**: Minimal data collection; sensitive information remains on device when possible.

> **Next phase**: Smart‑glasses integration (hands‑free camera + bone‑conducting audio) — see [Roadmap](#-roadmap).

---

##  Tech Stack

* **Framework**: Flutter (Dart)
* **Backend & Services**: Firebase (Auth, Firestore, Storage, Cloud Functions *optional*)
* **ML / Vision**: TensorFlow Lite (on‑device) or Firebase ML (cloud) — pluggable
* **Mapping & Navigation**: Google Maps Platform (Maps, Places, Directions)
* **Audio**: TTS (flutter\_tts), vibration/haptics

---

##  Project Structure (suggested)

```
eyenav/
├─ lib/
│  ├─ app.dart
│  ├─ main.dart
│  ├─ core/             # constants, theme, utils, error handling
│  ├─ data/             # repositories (Firestore, local), models
│  ├─ features/
│  │  ├─ detection/     # camera, TFLite/ML Kit, inference, overlays
│  │  ├─ guidance/      # navigation, TTS prompts, route logic
│  │  ├─ contacts/      # quick call/SMS
│  │  ├─ locations/     # saved places, geocoding
│  │  └─ settings/      # accessibility, permissions, language
│  └─ widgets/          # common UI components
├─ android/             # google-services.json here
├─ ios/                 # GoogleService-Info.plist here
├─ assets/              # images, tflite models, sounds
├─ test/                # unit & widget tests
└─ pubspec.yaml
```

---

##  Permissions

* **Camera** (object detection)
* **Microphone** *(optional)* (voice input)
* **Location** (navigation)
* **Phone/SMS** (quick contacts)
* **Vibration** *(optional)* (haptics)

Make sure to declare permissions in `AndroidManifest.xml` and `Info.plist` and provide in‑app rationale with accessibility‑friendly dialogs.

---

##  Accessibility Principles

* Full **screen reader** support (TalkBack/VoiceOver)
* **Large touch targets** (≥48dp) and high‑contrast UI
* **Haptics + Audio prompts** for critical actions
* **Offline fallback** where possible (cached maps, on‑device models)

---

##  Getting Started

### Prerequisites

* Flutter 3.x SDK
* Dart 3.x
* Android Studio / Xcode toolchains
* Firebase project with iOS + Android apps registered
* Google Maps API keys (Maps, Places, Directions)

### 1) Clone

```bash
git clone https://github.com/<your-org>/eyenav.git
cd eyenav
```

### 2) Install dependencies

```bash
flutter pub get
```

### 3) Configure Firebase

1. Create a Firebase project.
2. Add Android app (package id e.g. `com.example.eyenav`) and download `google-services.json` to `android/app/`.
3. Add iOS app and download `GoogleService-Info.plist` to `ios/Runner/`.
4. Enable **Authentication** (e.g., anonymous/sign‑in method you prefer).
5. Create **Cloud Firestore** database in production or test mode.
6. (Optional) Enable **Firebase ML** or include a **.tflite** model in `assets/`.

> Android: ensure `apply plugin: 'com.google.gms.google-services'` in `app/build.gradle` and classpath in project `build.gradle`.

### 4) Maps API Keys

* Create an API key in Google Cloud Console and enable Maps/Places/Directions.
* Android: add to `android/app/src/main/AndroidManifest.xml` under `<application>`:

```xml
<meta-data android:name="com.google.android.geo.API_KEY" android:value="YOUR_ANDROID_MAPS_KEY" />
```

* iOS: add to `ios/Runner/AppDelegate.swift`:

```swift
GMSServices.provideAPIKey("YOUR_IOS_MAPS_KEY")
```

### 5) Run

```bash
flutter run
```

---

##  Configuration

Set environment values via `--dart-define` or a build‑time env package:

```bash
flutter run \
  --dart-define=USE_ON_DEVICE_VISION=true \
  --dart-define=MAPS_API_KEY=xxxx \
  --dart-define=CRASH_REPORTING=false
```

Example `pubspec.yaml` excerpts:

```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_tts: ^4.0.0
  camera: ^0.11.0
  google_maps_flutter: ^2.7.0
  geolocator: ^12.0.0
  url_launcher: ^6.3.0
  cloud_firestore: ^5.4.0
  firebase_auth: ^5.3.0
  firebase_core: ^3.5.0
  # Optional ML choices
  tflite_flutter: ^0.10.4
  google_mlkit_object_detection: ^0.13.0
```

> Version pins above are examples; align with the latest compatible versions.

---

##  Data & Privacy

* Only store what’s necessary for core features (contacts, saved places).
* PII secured in Firestore with strict security rules.
* Media captured for detection **stays on device** unless the user opts into cloud mode.

---

## Screenshots / Demo

> Add gifs or screenshots here (detector overlay, quick contacts, saved locations, navigation prompts).

```
/docs/demo/
  detection.gif
  quick-contacts.png
  saved-locations.png
```

---

##  Roadmap

* [ ] **Smart Glasses Integration**

  * BLE connectivity (e.g., custom eyewear or off‑the‑shelf camera glasses)
  * Live camera stream to device for inference
  * Bone‑conduction audio for prompts
  * Gesture or tap‑to‑confirm interactions
* [ ] Multilingual TTS/ASR
* [ ] Offline maps + vector tiles
* [ ] On‑device navigation cues (beeps/haptics) for crosswalks & obstacles
* [ ] Voice commands

---


##  Acknowledgements

* Google Maps Platform, Firebase
* Flutter & Dart teams
* Accessibility communities and testers

---

> *Built with using Flutter + Firebase for a more accessible world.*
