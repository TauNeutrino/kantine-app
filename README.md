# Kantine App

[![Android CI](https://github.com/TauNeutrino/kantine-app/actions/workflows/android-ci.yml/badge.svg)](https://github.com/TauNeutrino/kantine-app/actions/workflows/android-ci.yml)
[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Android](https://img.shields.io/badge/Android-Kotlin-green)]()

Native Android App für die [Bessa Knapp-Kantine](https://web.bessa.app/knapp-kantine) – wochenbasierte Speiseplan-Übersicht mit DE/EN-Spracherkennung.

> Das **Web-Bookmarklet** für Browser ist im Schwester-Repository: [github.com/TauNeutrino/kantine-overview](https://github.com/TauNeutrino/kantine-overview)

## Tech Stack

| Bereich | Technologie |
|---------|-------------|
| UI | Jetpack Compose + Material 3 |
| DI | Hilt 2.52 |
| Networking | Retrofit 2.11.0 + OkHttp 4.12.0 |
| JSON | Moshi 1.15.1 + KSP |
| Lokale DB | Room 2.6.1 |
| Auth Storage | EncryptedSharedPreferences |
| Navigation | Navigation Compose 2.8.3 |
| ViewModel | Lifecycle ViewModel Compose 2.8.6 |

## Getting Started

Voraussetzungen: JDK 21, Android SDK (API 31–35), Android Studio empfohlen.

```bash
git clone https://github.com/TauNeutrino/kantine-app.git
cd kantine-app
./gradlew assembleDebug
```

## Tests

```bash
./gradlew test      # Unit Tests
./gradlew lint      # Lint
./gradlew connectedCheck  # Instrumentierte Tests (Gerät/Emulator)
```

## Release

- **CI:** Bei jedem Push/PR auf `main` baut `.github/workflows/android-ci.yml` Debug-APK, führt Lint und Tests aus und erzeugt ein signiertes Release-AAB.
- **Release:** Bei einem Tag `v*.*.*` erstellt `.github/workflows/release.yml` automatisch ein GitHub Release mit dem signierten AAB.

Voraussetzungen für Release-Builds:
- `SIGNING_KEY_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` und `KEY_PASSWORD` als GitHub Secrets hinterlegen.
- Siehe [GitHub Setup](docs/GITHUB_SETUP.md) für Branch-Schutz, Secrets und Play-Console-Berechtigungen.

Details:
- [Setup](docs/SETUP.md)
- [Testing](docs/TESTING.md)
- [Architektur](docs/ARCHITECTURE.md)
- [Android Signing](docs/android-signing.md)
- [Play Store Setup](docs/play-store-setup.md)
- [Play Store Release](docs/play-store-release.md)
- [GitHub Setup](docs/GITHUB_SETUP.md)

## Lizenz

MIT License – siehe [LICENSE](LICENSE).
