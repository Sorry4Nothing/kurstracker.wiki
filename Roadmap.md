# Roadmap

> [!TIP]
> Massgebend ist das Board: https://github.com/users/Sorry4Nothing/projects/3. Diese Seite zeigt den Plan vom 21.10.2026.

```mermaid
gantt
  dateFormat YYYY-MM-DD
  axisFormat %d.%m.
  section v1.0
  Cevi Corporate Design (#3)        :2026-10-20, 2026-10-31
  J+S-Status-Fehler (#5)            :2026-10-27, 2026-10-31
  Nominierungen speichern (#8)      :2026-11-02, 2026-11-13
  Nominierungs-Workflow (#9)        :2026-11-09, 2026-11-27
  CSRF und Rate Limiting (#18)      :2026-11-23, 2026-11-27
  Hosting und Deployment (#12)      :2026-11-30, 2026-12-11
  Cevi-DB-Anmeldung (#4)            :2026-11-16, 2026-12-18
  Datenschutz (#13)                 :2026-12-07, 2026-12-18
  Echte Gruppendaten (#10)          :2027-01-04, 2027-01-22
  Kurskatalog mit Terminen (#11)    :2027-01-11, 2027-01-22
  Security-Audit (#19)              :crit, 2027-01-11, 2027-01-22
  section v1.1
  J+S-Erinnerungen (#14)            :2027-02-01, 2027-02-26
```

## v1.0 · bis 22.01.2027

Alles bis zum Live-Betrieb mit der Cevi-DB.

| Issue | Arbeitspaket |
|---|---|
| #3 | Oberfläche im Cevi Corporate Design |
| #5 | Abgelaufener J+S-Status zeigt „in ca. -1 Monaten“ (Fehler) |
| #8 | Nominierungen dauerhaft speichern |
| #9 | Nominierungs-Workflow für die Stufenleitung |
| #18 | Schutz gegen CSRF und zu viele Anfragen |
| #12 | Hosting, Domain und automatisches Deployment |
| #4 | Anmeldung über die Cevi-DB (OAuth live) |
| #13 | Datenschutz und Berechtigungen |
| #10 | Planer mit echten Gruppendaten aus der Cevi-DB |
| #11 | Kurskatalog mit Terminen und Anmeldeschluss aus der Cevi-DB |
| #19 | Security-Audit vor dem Live-Betrieb |

Reihenfolge: Hosting (#12) vor der Cevi-DB-Anmeldung (#4), weil OAuth eine feste HTTPS-Adresse braucht. Speichern (#8) vor dem Nominierungs-Workflow (#9). Das Security-Audit (#19) folgt auf #12, #4, #13 und #18 und schliesst v1.0 ab: Vor dem Go-live dürfen keine kritischen oder hohen Befunde offen sein.

## v1.1 Betrieb & Erinnerungen · bis 26.02.2027

| Issue | Arbeitspaket |
|---|---|
| #14 | J+S-Erinnerungen per E-Mail |
