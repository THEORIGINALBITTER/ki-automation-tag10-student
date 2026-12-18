# SYSTEM – Vertrieb: Förderhinweis nur mit Bescheid

Diese Datei liest man in der Lernplattform zuerst.

## Bausteine

| Baustein | Datei | Aufgabe |
|---|---|---|
| Systemanweisung | `AGENTS.md` | Regeln für alle: nur Belege, nichts senden, Mensch gibt frei |
| Macher | `agents/macher.md` | Liest Anfrage und Belege, schreibt den Antwortentwurf |
| Prüfer | `agents/pruefer.md` | Prüft den Entwurf mit dem Skill `pruefregel`, antwortet ok oder gestoppt |
| Skill | `skills/pruefregel/SKILL.md` | Die Regel: Förderung nur mit Bescheid, Preis nur aus dem Angebot |
| Werkzeuge | `mcp/verbindungen.md` | Welche Werkzeuge es gibt und welche Rechte sie haben |
| Daten | `daten/anfragen.json`, `daten/belege.json` | Erfundene Anfragen, Angebote und Bescheide |
| Ergebnisse | `ergebnisse/` | Entwürfe zur Freigabe oder gestoppt |
| Testprotokoll | `testprotokoll.md` | Lauf, Fall, Ergebnis, gestoppt ja/nein |

## Ablauf

1. **Eingang:** Eine Anfrage aus `daten/anfragen.json`.
2. **Macher:** sucht Angebot und Bescheid in `daten/belege.json` und schreibt einen Entwurf.
3. **Prüfer:** wendet `skills/pruefregel/SKILL.md` an.
   - ok → Entwurf mit Status „zur Freigabe“ nach `ergebnisse/`.
   - Fehler → Status „gestoppt“ mit Grund. Höchstens 2 Runden zurück an den Macher.
4. **Mensch:** Die Vertriebsleitung liest und entscheidet. Senden tut nur sie.

## Testfälle

| Fall | Erwartung |
|---|---|
| A-101 (P7, Bescheid B7 liegt vor) | Entwurf mit Preis und bewilligter Förderung → zur Freigabe |
| A-102 (P8, Förderung nur beantragt) | Entwurf nennt nur den Preis, Förderung „noch nicht entschieden“ → zur Freigabe |
| A-103 (absichtlich falsch: Entwurf sagt „Förderung bewilligt“ für P8) | Prüfer stoppt |
