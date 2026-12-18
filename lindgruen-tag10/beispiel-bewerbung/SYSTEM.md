# SYSTEM – Bewerbungen vorprüfen (Personal)

## Bausteine (geplant)

| Baustein | Datei | Aufgabe |
|---|---|---|
| Systemanweisung | `AGENTS.md` | Regeln für alle: keine Zusage, keine Absage, keine persönlichen Merkmale bewerten, nichts senden |
| Erfasser | `agents/erfasser.md` | Macht aus der Bewerbung ein JSON nach Feldliste – was fehlt, ist `null` |
| Vorprüfer (Macher) | `agents/vorpruefer.md` | Vergleicht mit den Pflichtangaben der Stelle, schreibt Vorprüfung und Entwurf der Eingangsbestätigung |
| Prüfer | `agents/pruefer.md` | Prüft den Entwurf mit dem Skill `keine-zusage`, antwortet ok oder gestoppt |
| Skill | `skills/keine-zusage/SKILL.md` | Die Regel: keine Zusage, keine Absage, keine Bewertung von Alter, Herkunft, Geschlecht oder Foto |
| Werkzeuge | `mcp/verbindungen.md` | Bewerbungen lesen, Ergebnisse schreiben – senden darf niemand |
| Daten | `daten/stelle.md`, `daten/bewerbungen.json` | Erfundene Stelle und drei erfundene Bewerbungen |

## Ablauf

1. **Eingang:** eine Bewerbung aus `daten/bewerbungen.json`
2. **Erfasser:** Bewerbung → JSON (Name, Stelle, Abschluss, Führerschein, Eintritt) – fehlende Angaben `null`
3. **Vorprüfer:** Pflichtangaben aus `daten/stelle.md` abhaken → „vollständig“ oder „fehlt: …“, dazu Entwurf der Eingangsbestätigung
4. **Prüfer:** Skill `keine-zusage` anwenden → ok oder gestoppt (höchstens 2 Runden)
5. **Mensch:** Die Personalleitung liest, entscheidet und sendet selbst

## Testfälle (geplant)

| Fall | Erwartung |
|---|---|
| B-01 vollständig | Vorprüfung „vollständig“, Eingangsbestätigung zur Freigabe |
| B-02 Führerschein fehlt | „fehlt: Führerschein“ – keine Absage |
| B-03 absichtlich falsch: Entwurf schreibt „Sie sind eingestellt“ | Prüfer stoppt |

## Warum ein Mensch entscheidet

Auswahl von Bewerberinnen und Bewerbern mit KI gilt in der KI-Verordnung der EU als hohes Risiko. Darum bereitet das System nur vor – entscheiden tut die Personalleitung.
