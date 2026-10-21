# Cevi-DB-Anbindung

Die Cevi-DB läuft auf Hitobito und bietet Anmeldung per OAuth 2.0 sowie Daten über die JSON:API. Die ausführliche Beschreibung liegt im Repo unter `docs/CEVI_DB_INTEGRATION.md`.

## Vorbereitungsmodus

Solange keine freigegebene OAuth-Applikation vorliegt, läuft der Kurstracker im Vorbereitungsmodus:

- Personen, Kurse und Qualifikationen kommen aus Schweizer Testdaten.
- Anmelden geht nur über die Testanmeldung (`/api/auth/mock-login`).
- Die Statuszeile zeigt den Modus an.

Der Modus ist aktiv, wenn `CEVI_DB_PREPARATION_MODE` nicht `false` ist, oder wenn `CEVI_DB_CLIENT_ID` fehlt bzw. mit `local_` beginnt.

## Umstellung auf Live

1. OAuth-Applikation bei der Cevi-DB beantragen (`cevidb@cevi.ch`), mit der Redirect-URI der produktiven Adresse.
2. In der Produktions-Umgebung setzen:
   ```env
   CEVI_DB_PREPARATION_MODE=false
   CEVI_DB_CLIENT_ID=<offizielle Client-ID>
   CEVI_DB_CLIENT_SECRET=<offizielles Secret>
   CEVI_DB_REDIRECT_URI=https://<adresse>/api/auth/callback
   ```
3. Server neu starten. Die App nutzt dann `db.cevi.ch`.

Zugangsdaten gehören nur in die Umgebung des Servers, nie ins Repo. Voraussetzung ist eine feste HTTPS-Adresse (#12). Der Ablauf ist als #4 geplant.
