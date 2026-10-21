# Entwicklung

## Voraussetzungen

Node.js ab v20 und npm ab v9.

## Setup

```bash
git clone https://github.com/Sorry4Nothing/kurstracker.git
cd kurstracker
npm install
copy .env.example .env.local    # Windows; macOS/Linux: cp .env.example .env.local
npm run dev
```

Ohne weitere Einstellungen startet die App im Vorbereitungsmodus mit Testdaten.

## Befehle

| Befehl | Zweck |
|---|---|
| `npm run dev` | Server mit automatischem Neustart bei Änderungen |
| `npm start` | Server ohne Neustart |
| `npm test` | Tests (`node --test`) |
| `npm run env:check` | Prüft die Konfiguration |

## Konfiguration

Variablen in `.env.local` (lokal) bzw. `.env` (Server). Vorlage: `.env.example`.

| Variable | Bedeutung |
|---|---|
| `APP_ENV` | Umgebung, z. B. `development` |
| `PORT` | Port des Servers |
| `APP_URL` | Öffentliche Adresse der App |
| `SESSION_SECRET` | Schlüssel zum Signieren der Session-Cookies |
| `CEVI_DB_BASE_URL` | Adresse der Cevi-DB |
| `CEVI_DB_PREPARATION_MODE` | `false` schaltet den Vorbereitungsmodus aus |
| `CEVI_DB_CLIENT_ID`, `CEVI_DB_CLIENT_SECRET` | OAuth-Zugang zur Cevi-DB |
| `CEVI_DB_REDIRECT_URI` | Rücksprungadresse nach dem Login |
| `CEVI_DB_SERVICE_TOKEN` | Optional: Token für Abfragen im Hintergrund |

`.env.local` und `.env` sind nicht im Repo und dürfen es nie sein.

## Tests

`test/kurstracker.test.js` deckt Anmeldung, Sessions, Rechte, API-Antworten und die Logik von Kursbaum und Planer ab.
