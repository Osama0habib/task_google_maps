# 📍 Live Location Tracker

A Flutter app that tracks the user's live location on Google Maps and syncs it with Firebase. Built with Clean Architecture and BLoC.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white) ![BLoC](https://img.shields.io/badge/BLoC-1389FD?style=for-the-badge&logo=flutter&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black) ![Google Maps](https://img.shields.io/badge/Google_Maps-4285F4?style=for-the-badge&logo=googlemaps&logoColor=white)

## ✨ Features

- User sign-in
- Live location stream with geolocator
- Location pushed to Firebase Realtime Database
- Markers loaded from an API and streamed in real time
- Push notifications with Firebase Cloud Messaging

## 🧰 Tech Stack

| Area | Used |
|---|---|
| Architecture | Clean Architecture |
| State management | flutter_bloc (Auth, Map, Location blocs) |
| DI | get_it |
| Functional errors | dartz |
| Maps | google_maps_flutter, geolocator |
| Backend | Firebase Realtime Database, Firebase Messaging |
| Networking | Dio |

## 🚀 Getting Started

```bash
git clone https://github.com/Osama0habib/task_google_maps.git
cd task_google_maps
flutter pub get
flutter run
```

## 🔑 Configuration

1. Add your Google Maps API key in `android/app/src/main/AndroidManifest.xml` (and the iOS AppDelegate).
2. Configure Firebase for your own project (`flutterfire configure`).

## 👨‍💻 Author

**Osama Habib**, Flutter & mobile developer

[![GitHub](https://img.shields.io/badge/GitHub-Osama0habib-181717?style=flat&logo=github)](https://github.com/Osama0habib)
