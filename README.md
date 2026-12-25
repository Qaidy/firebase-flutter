# Auth & Notes App

A simple Flutter app using **Firebase Authentication** and **Cloud Firestore**.

## Features

- **Authentication**: Sign up, sign in, email verification, and a *Remember login* option (`SharedPreferences`).
- **Home**: User dashboard summary.
- **Notes**: Real-time create, edit, status update, and delete via Firestore (`users/{userId}/notes/{noteId}`).
- **Profile**: Account details and sign out.

## Getting Started

1. Install dependencies:
   ```bash
   flutter pub get
   ```
2. Run on a Firebase-supported platform (**Android**, **iOS**, **Web**, **macOS**, or **Windows**):
   ```bash
   # Example on Web
   flutter run -d web-server

   # Example on Android / specific device
   flutter devices
   flutter run -d <device-id>
   ```

> **Note:** Do not target **Linux desktop**, as the Firebase plugins (`firebase_core`, `firebase_auth`, `cloud_firestore`) do not support Linux and `DefaultFirebaseOptions` will throw an `UnsupportedError`.

## Running Tests

```bash
flutter test
```
