# API

Alle Endpunkte liegen unter `/api` und antworten mit JSON. Ausser Login und Systemstatus brauchen alle eine angemeldete Session.

## Anmeldung

| Methode | Pfad | Zweck |
|---|---|---|
| GET | `/api/auth/login` | Startet die Anmeldung über die Cevi-DB (OAuth) |
| GET | `/api/auth/mock-login` | Testanmeldung, **nur im Vorbereitungsmodus** |
| GET | `/api/auth/callback` | Rücksprung der Cevi-DB nach dem Login; prüft den `state`-Cookie. Im Vorbereitungsmodus Weiterleitung auf `/?error=preparation_mode` |
| GET | `/api/auth/me` | Angemeldete Person, ihre Rollen und `canUsePlanner` |
| POST | `/api/auth/logout` | Abmelden |

## Kurse und Personen

| Methode | Pfad | Zweck |
|---|---|---|
| GET | `/api/courses` | Kursanlässe aus der Cevi-DB |
| GET | `/api/user/history` | Kurshistorie der angemeldeten Person |
| GET | `/api/user/qualifications` | Qualifikationen (J+S, Scharleitung, SLRG …) |

## Ausbildungsbaum

| Methode | Pfad | Zweck |
|---|---|---|
| GET | `/api/tree/structure` | Kurse und Verbindungen für die Karte |
| GET | `/api/tree/evaluation` | Baum bewertet für die angemeldete Person |
| GET | `/api/tree/path/:courseId` | Weg zum Zielkurs und was noch fehlt |

## Planer (nur mit Planungsrecht)

Rollen: `abteilungsleiter`, `stufenleiter`, `kader`, `kursleiter`, `admin`. Ohne diese Rolle antworten die Endpunkte mit 403.

| Methode | Pfad | Zweck |
|---|---|---|
| GET | `/api/planner/overview` | Gruppe, Analyse und bestehende Nominierungen |
| POST | `/api/planner/propose` | Kursvorschlag für eine Person; der Kurs muss im Katalog existieren |

## System

| Methode | Pfad | Zweck |
|---|---|---|
| GET | `/api/system/status` | Umgebung und konfigurierter Cevi-DB-Modus (keine echte Verbindungsprüfung) |

## Fehler

Fehler kommen als `{ "error": "<Meldung>" }`. Die Cevi-DB-Anbindung meldet 401, wenn das Token fehlt oder abgelaufen ist, und 502, wenn die Cevi-DB nicht antwortet.
