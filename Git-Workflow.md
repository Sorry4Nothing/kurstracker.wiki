# Git-Workflow

## Branches

| Branch | Zweck |
|---|---|
| `master` | Release |
| `main` | Entwicklungsumgebung: Stand, aus dem Instanzen veröffentlicht werden |
| `develop` | Integration: hier landen fertige Features zuerst |
| `feature/<nr>-<name>` | ein Issue, z. B. `feature/9-nominierungs-workflow` |
| `fix/<nr>-<name>` | ein Fehler, z. B. `fix/5-js-status-abgelaufen` |

In `master`, `main` und `develop` wird nie direkt committet. Jede Änderung kommt per Pull Request und wird auf GitHub gemergt.

## Ablauf pro Issue

1. **Start:** Branch von `develop` abzweigen. Auf dem Board Status „In Arbeit“ und Startdatum setzen.
2. **Umsetzen:** ein Branch und ein Pull Request pro Issue.
3. **Pull Request** nach `develop` mit `Closes #<nr>` in der Beschreibung. Labels und Milestone wie beim Issue. Status „Review“.
4. **Merge** auf GitHub. Danach Status „Fertig“, `develop` aktualisieren, nächstes Issue.

## Board

Das GitHub Project hat die Spalten **Backlog → Bereit → In Arbeit → Review → Fertig** und die Felder Bereich, Priorität, Aufwand, Start und Ziel. Auf dem Board stehen nur Arbeitspakete am Produkt, keine reinen Entwicklungsaufgaben.

## Labels

| Label | Bedeutung |
|---|---|
| `bug` | Fehler |
| `enhancement` | neue Funktion |
| `backend`, `frontend`, `cevi-db`, `planner`, `design`, `tests` | Bereich |
| `needs-triage` | muss noch beurteilt werden |
| `question` | Infos fehlen |
| `ready` | geklärt, bereit zur Umsetzung |
| `wontfix` | wird nicht umgesetzt |
