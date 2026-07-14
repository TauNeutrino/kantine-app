# GitHub Repository Setup

Diese Checkliste beschreibt die Einstellungen, die für das `kantine-app`-Repository vorbereitet bzw. manuell vervollständigt werden müssen.

---

## 1. Repository-Grundeinstellungen

Unter **Settings → General**:

| Einstellung | Empfohlener Wert | Begründung |
|-------------|------------------|------------|
| **Default branch** | `main` | Einheitlicher Standard |
| **Automatically delete head branches** | ✅ Aktiviert | Aufräumen nach Merge |
| **Allow squash merging** | ✅ Aktiviert | Saubere Commit-Historie |
| **Allow rebase merging** | ❌ Deaktiviert | Verhindert versehentliche Rebase-Merges |
| **Allow merge commits** | Optional | Bei Bedarf für vollständige Merge-History |

---

## 2. Branch-Schutzregeln

Unter **Settings → Branches** eine Regel für `main` anlegen:

| Einstellung | Wert |
|-------------|------|
| **Branch name pattern** | `main` |
| **Require a pull request before merging** | ✅ |
| **Require approvals** | 1 |
| **Dismiss stale PR approvals when new commits are pushed** | ✅ |
| **Require status checks to pass before merging** | ✅ |
| **Status checks that are required** | `build` (aus `Android CI`) |
| **Require branches to be up to date before merging** | ✅ |
| **Require conversation resolution before merging** | ✅ |
| **Include administrators** | Optional (empfohlen für kleines Team) |
| **Do not allow bypassing the above settings** | ✅ |

> **Hinweis:** Der Status-Check-Name lautet `build`, weil der Job im `android-ci.yml` so benannt ist. Nach dem ersten Workflow-Lauf erscheint er in der Auswahl.

---

## 3. Secrets und Variablen

Unter **Settings → Secrets and variables → Actions**:

### Repository Secrets

| Secret | Inhalt | Wozu |
|--------|--------|------|
| `SIGNING_KEY_BASE64` | Base64-kodiertes `release.jks` | Signiert Release-AAB in CI |
| `KEYSTORE_PASSWORD` | Keystore-Passwort | Wird von `keystore.properties` in CI übernommen |
| `KEY_ALIAS` | Key-Alias | Signing-Konfiguration |
| `KEY_PASSWORD` | Key-Passwort | Signing-Konfiguration |

> **Wichtig:** Das Keystore-Passwort und die Key-Daten müssen auch in der `app/build.gradle.kts` referenziert werden. Aktuell liest das Build-Script die Werte aus `keystore.properties`. Für CI empfiehlt es sich, die Signing-Konfiguration optional über Umgebungsvariablen zu ermöglichen.

### Optional: Play Store API Key

Für automatisierte Deployments via Fastlane:

| Secret | Inhalt |
|--------|--------|
| `PLAY_STORE_API_KEY` | JSON-Service-Account-Key für Play Console API |

Siehe [play-store-release.md](play-store-release.md#fastlane-supply-setup-optional).

---

## 4. Workflows

| Workflow | Datei | Trigger | Zweck |
|----------|-------|---------|-------|
| **Android CI** | `.github/workflows/android-ci.yml` | Push/PR auf `main` | Debug-Build, Lint, Tests, Release-AAB |
| **Release** | `.github/workflows/release.yml` | Tag `v*.*.*` | Erstellt GitHub Release mit AAB |

### Release-Ablauf

1. Versionsnummer in `app/build.gradle.kts` (`versionName` + `versionCode`) erhöhen
2. `CHANGELOG.md` aktualisieren
3. PR nach `main` mergen
4. Tag setzen: `git tag -a v1.2.3 -m "Release 1.2.3" && git push origin v1.2.3`
5. Der Release-Workflow erstellt automatisch ein GitHub Release mit dem signierten AAB

---

## 5. Play Console Berechtigungen

Für Team-Zugriff oder automatisierte Uploads:

### Manuelle Verwaltung

In der [Google Play Console](https://play.google.com/console):

1. **Nutzer & Berechtigungen** → **Nutzer einladen**
2. E-Mail-Adresse eingeben
3. Rolle wählen:
   - **Admin:** Vollzugriff (nur für Kontoinhaber)
   - **Release Manager:** Erstellen und verwalten von Releases
   - **Release Manager + Store Listing:** Inklusive Store-Eintrag
   - **Finance:** Nur Finanzdaten
4. **App-Berechtigungen** auf die Kantine-App einschränken
5. Einladung versenden

### API-Zugriff (für Fastlane)

1. Play Console → **Einstellungen** → **API-Zugriff**
2. **Google Cloud Projekt verknüpfen** oder bestehendes verwenden
3. **Service Account erstellen** mit Rolle **Owner** oder eingeschränkt **Android App Publisher**
4. JSON-Key herunterladen
5. In GitHub als `PLAY_STORE_API_KEY` hinterlegen

---

## 6. Dependabot / Sicherheitsupdates

Optional unter **Settings → Code security and analysis**:

- **Dependabot alerts**: ✅ Aktivieren
- **Dependabot security updates**: ✅ Aktivieren
- **Grouped version updates** für Gradle optional konfigurieren

---

## 7. Noch zu erledigen (manuell)

- [ ] `SIGNING_KEY_BASE64` Secret hinterlegen
- [ ] `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD` als Secrets hinterlegen (falls in CI verwendet)
- [ ] Branch-Schutz für `main` aktivieren
- [ ] Status-Check `build` als required markieren (nach erstem Workflow-Lauf)
- [ ] Play Console Nutzer/Berechtigungen konfigurieren
- [ ] Optional: `PLAY_STORE_API_KEY` für Fastlane hinterlegen
- [ ] Optional: Dependabot aktivieren
