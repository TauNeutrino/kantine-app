# Test-Anleitung

Diese Anleitung beschreibt, wie Tests für die Kantine Android App ausgeführt und geschrieben werden.

---

## Unit Tests

```bash
./gradlew test
```

**Test-Location:** `app/src/test/java/at/kaufi/kantine/`

**Bibliotheken:**
- **JUnit 4.13.2** – Test-Runner
- **MockK 1.13.12** – Mocking in Kotlin
- **kotlinx-coroutines-test 1.9.0** – Coroutine-Testing
- **Turbine 1.1.0** – Flow-Testing
- **MockWebServer 4.12.0** – API-Mocking

## Instrumentierte Tests (UI)

```bash
./gradlew connectedCheck
```

**Test-Location:** `app/src/androidTest/java/at/kaufi/kantine/`

**Bibliotheken:**
- **Compose UI Test** – Compose-Interaktionen
- **Hilt Android Testing** – DI in Tests
- **Screengrab 2.1.1** – Screenshots für Play Store

## Manuelles Testen

```bash
./gradlew assembleDebug
# Installiere die APK auf einem Gerät oder Emulator (API 31+)
```

Alternativ: Play Store Internal Testing Track (siehe [play-store-release.md](play-store-release.md)).

---

## Test-Philosophie

### Fokus

- **Business Logic testen** – ViewModels, Repositories, Use Cases
- **Externe Dependencies mocken** – API, Datenbank
- **UI-State-Transitionen testen** – nicht pixelgenaues Rendering

### Regression

- Schreibe einen Regression-Test **bevor** du einen Bug fixst
- Der Test reproduziert den Bug → Fix → Test wird grün

### Beispiel

```kotlin
@Test
fun `fetch menu updates state correctly`() = runTest {
    val repo = mockk<MenuRepository>()
    val vm = MenuViewModel(repo)
    // when/then/verify
}
```

---

## CI (GitHub Actions)

Das Projekt verwendet **GitHub Actions** für Continuous Integration.

### `Android CI` (`.github/workflows/android-ci.yml`)

- **Trigger:** Push/PR auf `main`
- **Schritte:**
  - Debug APK: `./gradlew assembleDebug`
  - Lint: `./gradlew lint`
  - Unit Tests: `./gradlew test`
  - Release AAB: `./gradlew bundleRelease` (nur bei Push, nicht PR)
- **Secrets:** `SIGNING_KEY_BASE64` (Base64-kodiertes Keystore für Release-Builds)

### Hinweis

Release-Builds (AAB mit Signing) sind auf GitHub Actions angewiesen, da das Signing-Keystore nur als Secret hinterlegt ist. Lokal können nur Debug-Builds und Tests ausgeführt werden.
