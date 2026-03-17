# VizFit AI — Deadlift Form Tracker

A Flutter mobile app that uses real-time AI pose detection to analyze deadlift form and provide instant audio/visual feedback.

## Overview

VizFit AI uses your device's camera and Google ML Kit to track 17 body landmarks in real time. During a calibration phase, the app measures your baseline torso extension. After calibration, it continuously monitors your form and plays an audio alert if your posture deviates more than 20% from your baseline.

## Features

- **Real-time pose detection** — skeleton overlay drawn on live camera feed with color-coded limbs (green/yellow/blue)
- **Automatic calibration** — 8-second baseline measurement using shoulder-to-hip distance, normalized by shoulder width to account for body size differences
- **Instant feedback** — audio alert (`badform.wav`) when form accuracy drops below 80%
- **User authentication** — register and log in with email/password; JWT token stored locally
- **Cross-platform** — targets Android, iOS, macOS, Windows, Linux, and Web

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Flutter 3.1.3+ / Dart |
| Pose detection | Google ML Kit Pose Detection `^0.9.0` |
| Camera | `camera ^0.10.5+5` |
| Audio feedback | `audioplayers ^5.2.0` |
| Local storage | `shared_preferences ^2.2.2` |
| HTTP client | `http ^1.1.0` |

## Project Structure

```
lib/
├── main.dart                   # App entry point & routing
├── start_page.dart             # Welcome screen
├── gametime.dart               # Session launcher
├── pose_detection.dart         # Pose detection page controller
├── donepage.dart               # Post-session summary
├── namechange.dart             # Update stored username
├── utils.dart                  # Asset extraction helpers
├── user_auth/
│   ├── loginpage.dart          # Login UI
│   └── registerpage.dart       # Registration + JWT storage
└── camera_pose/
    ├── pose_detector.dart      # Core form-analysis logic
    ├── detector_view.dart      # Switches between live and gallery modes
    ├── camera_view.dart        # Camera preview & frame streaming
    ├── gallery_view.dart       # Image selection from gallery
    └── painter/
        ├── pose_painter.dart           # Skeleton rendering
        └── coordinate_translator.dart  # Screen coordinate mapping
assets/
└── music/
    └── badform.wav             # Audio alert for poor form
```

## Getting Started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) 3.1.3 or higher
- Dart SDK (bundled with Flutter)
- Platform toolchain for your target device (Android SDK / Xcode for iOS)

### Install dependencies

```bash
flutter pub get
```

### Run

```bash
# Run on connected device or emulator
flutter run

# Run with a specific device
flutter run -d <device-id>
```

### Build

```bash
# Android APK
flutter build apk

# Android App Bundle
flutter build appbundle

# iOS
flutter build ios

# Web
flutter build web
```

### Analyze

```bash
flutter analyze
```

## How It Works

### Navigation Flow

```
StartPage → (Login / Register)
         → Gametime → PoseDetectorView (live camera + analysis)
                    → DonePage
```

### Form Analysis Algorithm

1. **Calibration (first 8 seconds)** — The app captures shoulder and hip landmark positions and records the torso height (vertical shoulder-to-hip distance). This is normalized against shoulder width so users of different body sizes get a consistent baseline.

2. **Active tracking** — Each camera frame runs through ML Kit's accurate pose model. Landmarks with less than 90% confidence are ignored.

3. **Bad-form detection** — The current torso extension is compared to the calibrated baseline. If the ratio falls below 80%, `badform.wav` plays.

4. **Platform image format** — Android streams frames as NV21; iOS uses BGRA8888. `camera_view.dart` handles the conversion for each platform.

### Backend API

User registration posts to:

```
POST http://<backend-host>:3000/api/register
Body: { username, email, password }
```

The returned JWT is stored in `SharedPreferences` under the key `token`.

## Status

The project is actively in development. Core pose detection and audio feedback are functional. Authentication UI is complete; full backend integration is in progress.
