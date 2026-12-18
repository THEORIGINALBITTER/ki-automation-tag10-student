# Beispiel: KI-Automatisierung Bewerbung

Ein KI-System für die eigene Jobsuche: Es sammelt Stellenanzeigen (z. B. aus LinkedIn, Indeed, der Jobbörse der Arbeitsagentur), filtert sie nach **deinem Filter**, zeigt dir die passenden – und wenn **du** dich entscheidest, erzeugt es die ganze Bewerbung als Entwurf. Abschicken tust du selbst.

Alle Personen, Firmen und Anzeigen sind erfunden. Kein echter Lebenslauf im Portfolio.

## Mein Plan in drei Sätzen (zum Vorstellen)

1. **Ziel:** Statt jeden Tag zwanzig Anzeigen zu lesen, sehe ich nur die, die zu meinem Filter passen – mit Grund.
2. **Vorgang:** Anzeigen kommen in `stellen/eingang/`, das System filtert und bewertet sie, ich entscheide in `stellen/entscheidung.md`, dann schreibt es Anschreiben, Lebenslauf-Auszug, Mail-Entwurf und Checkliste.
3. **Teurer Fehler, den es verhindert:** Eine Bewerbung mit erfundenen Qualifikationen – der Prüfer lässt nur durch, was in `profil/profil.md` steht.

## Ergebnis

- `stellen/passend.md` – Treffer mit Punkten und Grund, Aussortiertes mit Grund
- `bewerbungen/<Stelle>/` – Anschreiben, Lebenslauf-Auszug, Mail-Entwurf, Checkliste (Status „zur Freigabe“)
- `testprotokoll.md`, `verbesserungen.md`

## Stand

| Version | Was liegt im Ordner |
|---|---|
| 1 · Plan | README.md, SYSTEM.md, AGENTS.md, profil/, stellen/eingang/ |
| 2 · läuft | agents/, skills/, stellen/passend.md, bewerbungen/, testprotokoll.md |
| 3 · verbessert | verbesserungen.md nach dem Fremdtest |
