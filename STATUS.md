# Fahrplan-Roboter — Status

> **Diese Datei schreibt der Roboter selbst** — bitte nicht von Hand ändern.
> Zuletzt aktualisiert: **16.12.2026, 01:33 Uhr** (Berliner Zeit)

---

## 1. Roboter-Lauf (dienstags 04:00 UTC)

✅ **OK — neuer Fahrplan übernommen**

| | |
|---|---|
| Zeitpunkt | 16.12.2026, 01:33 Uhr |
| Fahrplan-Stand in `feed/` | 2026-12-12 (vor 4 Tagen) |
| Daten | 33.107 Fahrten · 300 Linien · 3.064 Halte |
| Nach `feed/` übernommen | ja |
| Plausibilitäts-Prüfung | an (Schwelle 50 %) |

---

## 2. Wächter-Lauf (samstags 06:00 UTC)

Der Wächter lädt nichts herunter. Er prüft nur, ob der Fahrplan in `feed/` zu alt geworden ist — also ob der Dienstags-Lauf heimlich nicht mehr stattfindet.

✅ **OK — der Fahrplan ist frisch genug**

| | |
|---|---|
| Zeitpunkt | 12.12.2026, 22:50 Uhr |
| Fahrplan-Stand in `feed/` | 2026-12-05 (7 Tage alt) |
| Erlaubt | höchstens 10 Tage |
| Laut Daten gültig bis | 2027-03-31 |

---

## Zeichen-Erklärung

| Zeichen | Bedeutung |
|---|---|
| ✅ OK | alles in Ordnung |
| ⚠️ Keine Änderung | der Lauf war erfolgreich, es gab aber nichts Neues — **kein Fehler** |
| ❌ FEHLGESCHLAGEN | es kamen keine brauchbaren Daten — der alte Fahrplan bleibt stehen |

Der Fahrplan-Inhalt selbst (die `.csv.gz`-Dateien und `feed/meta.json`) wird hier nie beschrieben.
