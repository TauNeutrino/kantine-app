# Architekturübersicht

Dieses Repository enthält die native Android-App für die Knapp-Kantine. Sie verwendet die **Bessa API** (`https://web.bessa.app/knapp-kantine`), authentifiziert sich per HTTP Basic Auth und arbeitet mit token-basierten Sitzungen.

## Architektur

Die App folgt der **MVVM-Architektur** mit **Repository-Pattern**. Die Schichtung ist strikt getrennt: UI kommuniziert nur mit ViewModels, ViewModels nutzen Repositories, Repositories orchestrieren lokale und entfernte Datenquellen.

## Schichten

```
┌──────────────────────────────────────────────────┐
│  UI Layer (Compose Screens)                      │
│  ┌──────────┐  ┌────────────┐  ┌──────────────┐ │
│  │  Screens  │  │ ViewModels │  │  Navigation  │ │
│  │  (Compose)│  │ (StateFlow)│  │ (Nav Compose)│ │
│  └──────────┘  └─────┬──────┘  └──────────────┘ │
├──────────────────────┼───────────────────────────┤
│  Domain Layer        │                           │
│  ┌───────────────────┼───────────────────┐       │
│  │  i18n / Splitter  │                   │       │
│  └───────────────────┼───────────────────┘       │
├──────────────────────┼───────────────────────────┤
│  Data Layer          ▼                           │
│  ┌──────────────────────────────────────────┐    │
│  │  Repository                              │    │
│  │  ┌──────────────┐  ┌──────────────────┐  │    │
│  │  │  Room DB      │  │  API Service     │  │    │
│  │  │  (Cache)      │  │  (Retrofit)      │  │    │
│  │  └──────────────┘  └────────┬─────────┘  │    │
│  └──────────────────────────────┼────────────┘    │
└─────────────────────────────────┼──────────────────┘
                                  │
                           Bessa API (HTTPS)
```

## Netzwerkschicht

```
BessaApi (Retrofit Interface)
  └── BessaInterceptor (fügt Auth-Token in Header ein)
       └── TokenProvider (liefert Token aus EncryptedSharedPreferences)
            └── DTOs (Moshi @JsonClass)
                 └── Data Mappers
                      └── Domain Model
                           └── UI State
```

## Dependency Injection (Hilt)

- **NetworkModule** – Retrofit, OkHttpClient, Moshi
- **DatabaseModule** – Room Database, DAOs
- **AuthModule** – EncryptedSharedPreferences, TokenProvider

## State-Management

ViewModels exponieren `StateFlow`-Objekte, die in Compose als State collected werden. Jeder Screen hat ein eigenes ViewModel, das über Hilt injected wird.

## Datenhaltung

| Daten | Speicherort | Zweck |
|-------|-------------|-------|
| Auth-Token | EncryptedSharedPreferences | Sitzungspersistenz |
| Menü-Cache | Room Database | Offline-Zugriff |
| UI-State | ViewModel StateFlow | Aktuelle Ansicht |

## Build-Pipeline

```
Kotlin-Quellen ──> KSP (Moshi, Room, Hilt) ──> Compile ──> R8/ProGuard ──> AAB
```

## Sicherheit

- **Kommunikation:** HTTPS mit TLS 1.3 für alle API-Aufrufe
- **Auth-Token:** Verschlüsselt in EncryptedSharedPreferences
- **Passwörter:** Werden niemals lokal gespeichert, nur zur Authentifizierung an Bessa API gesendet
- **Tracking:** Keine Analytics, kein Crash Reporting, kein Tracking

