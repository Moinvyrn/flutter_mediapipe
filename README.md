# Hand Landmarks (flutter_mediapipe)

Pick a photo of a hand and the app finds its 21 joints on-device with Google MediaPipe, then draws the hand skeleton in Flutter.

![Flutter](.github/badges/flutter.svg)
![Dart](.github/badges/dart.svg)
![Kotlin](.github/badges/kotlin.svg)
![MediaPipe](.github/badges/mediapipe-hand-landmarker.svg)
![Platform](.github/badges/platform-android.svg)
![License: MIT](.github/badges/license-mit.svg)

<p align="center">
  <img src="docs/media/demo.gif" alt="Demo: a hand photo is loaded and its 21 landmarks are drawn" width="720">
</p>
<p align="center"><a href="docs/media/demo.mp4">Watch the full-quality video</a> · <a href="https://portfolio.mwien.com/projects/hand-landmarks">Project page</a></p>

## How it works

1. **LOAD** picks an image from the gallery (`image_picker`).
2. **MARKER** sends the image bytes and the target view size to native Android code over a `MethodChannel` (`flutter_mediapipe`).
3. In `MainActivity.kt`, MediaPipe's **Hand Landmarker** runs on the GPU delegate in image mode and returns the 21 normalized landmarks plus the standard hand connections.
4. Kotlin scales the points to the view size and sends back two lists: `points` and `lines`.
5. A Flutter `CustomPainter` draws the joints (green) and bones (red).

Everything runs on the phone. No network calls, no server.

## Features

- On-device hand landmark detection with MediaPipe Tasks Vision
- GPU-accelerated inference, one hand per image, 0.5 confidence thresholds
- Flutter-to-Kotlin bridge through a platform `MethodChannel`
- Custom canvas rendering of the hand skeleton

## Tech stack

- Flutter / Dart (UI, image picking, drawing)
- Kotlin (native Android side)
- MediaPipe Tasks Vision (`com.google.mediapipe:tasks-vision`) with the bundled `hand_landmarker.task` model

## Project structure

```
lib/
├── main.dart          # UI, image picker, MethodChannel call, result parsing
└── image_paint.dart   # CustomPainter for landmarks and connections

android/app/src/main/
├── kotlin/.../MainActivity.kt   # MethodChannel handler + MediaPipe Hand Landmarker
└── assets/hand_landmarker.task  # MediaPipe model bundle
```

## Getting started

Requirements: Flutter SDK (Dart 3.5+), an Android device or emulator on API 24 or newer.

```bash
git clone https://github.com/Moinvyrn/flutter_mediapipe.git
cd flutter_mediapipe
flutter pub get
flutter run
```

The model ships in the repo, so no extra download is needed.

## Status

This is a focused experiment in bridging Flutter to a native ML library. Detection is implemented for Android and works on still images. The iOS side has no native handler yet, and live camera detection is not part of this version.

## About

Built by **Mueen Aly**, a mobile developer working in Flutter, Swift and Kotlin.
Portfolio: [portfolio.mwien.com](https://portfolio.mwien.com) · GitHub: [@Moinvyrn](https://github.com/Moinvyrn)

Released under the [MIT License](LICENSE).
