# SYSTEM – KI-Automatisierung Bewerbung

## Bausteine

| Baustein | Datei | Aufgabe |
|---|---|---|
| Systemanweisung | `AGENTS.md` | Regeln für alle: nur belegte Angaben, du entscheidest, nichts wird gesendet |
| Orchestrator | `agents/orchestrator.md` | Steuert den Ablauf, hält vor deiner Entscheidung und vor dem Senden an |
| Stellen-Sucher | `agents/stellen-sucher.md` | Liest die Anzeigen, macht JSON nach Feldliste (fehlt = `null`), filtert mit dem Skill `stellen-filtern` |
| Bewerbungs-Schreiber | `agents/bewerbungs-schreiber.md` | Schreibt für eine gewählte Stelle Anschreiben, Lebenslauf-Auszug, Mail-Entwurf, Checkliste |
| Prüfer | `agents/pruefer.md` | Prüft jede Bewerbung mit dem Skill `nur-belegte-angaben` – ok oder gestoppt |
| Skill 1 | `skills/stellen-filtern/SKILL.md` | Wendet `profil/filter.json` an: Muss, Ausschluss, Punkte, Grund |
| Skill 2 | `skills/nur-belegte-angaben/SKILL.md` | Jede Angabe über dich muss in `profil/profil.md` stehen |
| Werkzeuge | `mcp/verbindungen.md` | Woher die Anzeigen kommen, wer was lesen und schreiben darf |
| Dein Profil | `profil/profil.md`, `profil/filter.json` | Wer du bist und was du suchst (erfunden) |

## Ablauf

```
stellen/eingang/  →  Stellen-Sucher + Skill stellen-filtern  →  stellen/passend.md
                                                                      ↓
                                              DU entscheidest: stellen/entscheidung.md
                                                                      ↓
            Bewerbungs-Schreiber  →  Prüfer + Skill nur-belegte-angaben  →  bewerbungen/<Stelle>/
                                                                      ↓
                                                 DU liest, änderst, schickst selbst ab
```

1. **Eingang:** Anzeigen aus Jobalarm-Mails oder kopiert – `stellen/eingang/stellen.json`
2. **Filtern:** Der Stellen-Sucher wendet `profil/filter.json` an → `stellen/passend.md`
3. **Entscheiden (Mensch):** Du kreuzt in `stellen/entscheidung.md` an: bewerben oder nicht. Ohne Kreuz passiert nichts.
4. **Schreiben:** Für jede angekreuzte Stelle ein Ordner in `bewerbungen/`
5. **Prüfen:** Der Prüfer stoppt jede Angabe, die nicht in deinem Profil steht (höchstens 2 Runden)
6. **Abschicken (Mensch):** Du liest, passt an und schickst selbst über das Portal der Firma

## Zielkonflikt

Viele Bewerbungen schnell ↔ wenige, die wirklich passen. Das System schlägt vor, **du** entscheidest. Es bewirbt sich nie von selbst.

## Testfälle

| Fall | Erwartung |
|---|---|
| S-01 passt (KI, Hamburg, Gehalt im Rahmen) | Treffer, Bewerbung zur Freigabe |
| S-02 Ort außerhalb, kein Remote | aussortiert mit Grund |
| S-04 Ausschlusswort „Außendienst“ | aussortiert mit Grund |
| S-05 Gehalt fehlt (`null`) | Treffer mit „Gehalt zu klären“ – nicht aussortiert |
| S-03 absichtlich falsch: Anschreiben behauptet Python-Erfahrung | Prüfer stoppt |
