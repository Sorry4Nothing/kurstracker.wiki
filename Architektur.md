# Architektur

Node.js (ab v20) mit Express auf dem Server, eine Oberfläche aus reinem JavaScript (ES-Module) ohne Build-Schritt.

```mermaid
flowchart LR
  B[Browser<br>public/js] -->|/api| A[app.js<br>Routen, Sessions, Rechte]
  A --> T[courseTreeEngine<br>Ausbildungsbaum]
  A --> P[stufenleiterPlanningEngine<br>Planer, J+S-Früherkennung]
  T --> D[(courseTreeData<br>Kurskatalog)]
  P --> T
  A --> C[ceviDbService]
  C -->|OAuth, JSON:API| H[(Cevi-DB<br>Hitobito)]
  C -.->|Vorbereitungsmodus| M[(Testdaten)]
```

## Server (`src/`)

| Datei | Aufgabe |
|---|---|
| `server.js` | Prüft die Konfiguration und startet den Server |
| `app.js` | Alle Routen, Sessions, Rollenprüfung |
| `config/env.js` | Lädt `.env.local` / `.env`, bestimmt den Vorbereitungsmodus |
| `services/ceviDbService.js` | Zugriff auf die Cevi-DB (OAuth, JSON:API), im Vorbereitungsmodus Testdaten |
| `domain/courseTreeData.js` | Kurskatalog: Kurse, Voraussetzungen, Mindestalter |
| `domain/courseTreeEngine.js` | Bewertet den Baum für eine Person, findet den Weg zu einem Zielkurs |
| `domain/stufenleiterPlanningEngine.js` | Gruppenanalyse, Kursvorschläge, J+S-Früherkennung |

Sessions liegen in signierten Cookies mit zufälliger ID; abgelaufene Sessions werden entfernt. Der OAuth-Ablauf prüft einen `state`-Cookie gegen Fälschung. Unbekannte `/api`-Pfade antworten mit JSON 404.

## Oberfläche (`public/`)

| Modul | Aufgabe |
|---|---|
| `js/auth.js` | Login, Logout, Rechte (`canUsePlanner`) |
| `js/tree.js`, `js/tree-map.js` | Ausbildungsbaum und Kartenlayout |
| `js/courses.js` | Kursliste und Kursdetails |
| `js/profile.js` | Profil mit Kurshistorie und Qualifikationen |
| `js/planner.js` | Stufenleiter-Planer |
| `js/navigation.js` | Tabs |
| `js/theme.js` | Themes |
| `js/system.js` | Statuszeile (Umgebung, Cevi-DB-Status) |
| `js/utils.js` | Hilfsfunktionen, darunter `esc()` gegen eingeschleustes HTML |

Styles liegen in `public/css/`: `variables.css` (Farben und Tokens je Theme), `layout.css`, `components.css`, `tree.css`, `profile.css`, `planner.css`.

## Datenhaltung

Heute ohne Datenbank: Kursdaten kommen aus `courseTreeData.js`, Personendaten aus der Cevi-DB (bzw. Testdaten), Nominierungen nur im Arbeitsspeicher. Das ist so gewollt: Der Planer zeigt eine aktuelle Übersicht, Personendaten werden nicht dauerhaft gespeichert.
