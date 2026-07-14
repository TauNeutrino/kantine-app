# Entwicklungsumgebung einrichten

Diese Anleitung beschreibt, wie du die Entwicklungsumgebung für die Kantine Android App einrichtest.

---

## Voraussetzungen

| Tool | Version | Zweck |
|------|---------|-------|
| JDK | 21 | Android Build |
| Android Studio | Hedgehog+ | Android Entwicklung |
| Android SDK | API 31–35 | Android Build |
| Git | – | Versionsverwaltung |

---

## Setup

### In Android Studio

1. Öffne Android Studio
2. **File → Open** → wähle das Projekt-Root
3. Warte auf den Gradle-Sync (lädt Dependencies automatisch)

### Ohne Android Studio

```bash
# Repository klonen
git clone https://github.com/TauNeutrino/kantine-app.git
cd kantine-app

# Debug APK bauen
./gradlew assembleDebug

# Unit Tests ausführen
./gradlew test

# Release AAB bauen (benötigt Keystore)
./gradlew bundleRelease
```

### Keystore für Release-Builds

Für Release-Builds wird ein signierter Keystore benötigt:

1. Lege `keystore.properties` an (siehe [android-signing.md](android-signing.md))
2. Platziere `release.jks` in `keystore/`
3. Führe `./gradlew bundleRelease` aus

> **Warnung:** Der Keystore ist unersetzlich. Ohne ihn kann die App nicht unter `at.kaufi.kantine` aktualisiert werden. Sichere ihn an einem verschlüsselten Ort.

---

## Common Tasks

| Aufgabe | Befehl |
|---------|--------|
| Debug APK | `./gradlew assembleDebug` |
| Unit Tests | `./gradlew test` |
| Instrumentierte Tests | `./gradlew connectedCheck` |
| Release AAB | `./gradlew bundleRelease` |
| Clean Build | `./gradlew clean` |

---

## Weiterführende Dokumentation

- [Architektur](ARCHITECTURE.md) – Systemarchitektur der App
- [Testing](TESTING.md) – Test-Anleitung und Test-Philosophie
- [Android Signing](android-signing.md) – Keystore-Setup
- [Play Store Setup](play-store-setup.md) – Google Play Console Einrichtung
- [Play Store Release](play-store-release.md) – Release-Workflow
