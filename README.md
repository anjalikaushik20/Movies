# Movies

A Flutter app for browsing a shared list of movies and adding, editing and deleting entries. The data is stored in Cloud Firestore.

[Demo video](https://drive.google.com/drive/folders/19V7j-Djr0lU3ikYA9iBMkdQmNCxsHtBO?usp=sharing) · [Android APK](https://drive.google.com/drive/folders/1-oK2upVvhvUSnY1-LMuKKLaW5xRPRU9A?usp=sharing)

## What it does

- **Feed:** lists the documents in the Firestore `movies` collection and opens a detail page for each.
- **Dashboard:** adds a movie with a title, name and description, and edits or deletes existing ones.

## Limits

- The login screen does not authenticate. Its button opens the dashboard directly, and the Google sign-in code in `lib/Auth/login.dart` is not connected to it.
- The image picker can take or choose a photo, but the photo is not saved with the movie. Every movie shows the same bundled picture.

## Layout

| Path | Contents |
|---|---|
| `lib/home.dart` | Start screen with links to the feed and login |
| `lib/feed.dart` | Read-only feed |
| `lib/dashboard.dart` | Links to adding a movie and to the editable feed |
| `lib/Auth/` | Login screen, editable feed and detail page with edit and delete |
| `lib/movie/` | Forms to add and edit a movie, image picker, read-only detail page |

## Run it

The project was written in 2021 for Flutter 2 and does not use null safety, so it needs a Dart 2 release (the lock file asks for Dart 2.13 or later). The Android app needs SDK 23 or later. To use your own Firebase project, replace `android/app/google-services.json`. There is no Firebase configuration for iOS or web.

```bash
flutter pub get
flutter run
```

`test/widget_test.dart` is the unmodified Flutter counter template and does not test this app.
