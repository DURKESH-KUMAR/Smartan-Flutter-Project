# Smartan Flutter App

> A Flutter app that shows the Smartan 3D keypoint animation viewer on a phone.

The app opens the [Smartan web viewer](https://github.com/DURKESH-KUMAR/smartan) in a full-screen WebView, so it needs an internet connection.

## Files

- `lib/main.dart` - the app and its WebView
- `pubspec.yaml` - dependencies
- `android/`, `ios/`, `web/` - platform projects
- `base.apk` - ready-built Android app

## Getting started

To try it quickly, install `base.apk` on an Android phone.

To run it from source, install the Flutter SDK (Dart 3.0 or later), then:
```bash
git clone https://github.com/DURKESH-KUMAR/Smartan-Flutter-Project.git
cd Smartan-Flutter-Project
```

```bash
flutter pub get
flutter run
```
To show a different page, change the address in `lib/main.dart`.

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
