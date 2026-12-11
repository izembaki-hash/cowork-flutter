# Badge face login in Flutter

Opens coworking doors and desks with a face instead of a badge. I put this together in Dart for Flutter.

Members enrol once. The door reader sends a capture and gets back a member id or nothing.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## Setup

1. Run `flutter pub get`.
2. Check the path to the plugin in `pubspec.yaml`.
3. Run `flutter run` on a phone. The camera doesn't work in the simulator.

## Files

- `lib/main.dart`
- `pubspec.yaml`

## Notes

The gallery lives on the device, so enrolled faces are gone after an uninstall.

Thanks for reading. Pull requests with small fixes are fine.
