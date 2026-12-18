# Fall Vertrieb – Förderung nur mit Bescheid

**Frage der Kundschaft:** „Wie hoch sind Angebot und bewilligte Förderung?“

**Regel:** Eine Förderung gilt nur als bewilligt, wenn ein Bescheid zur selben Angebotsnummer vorliegt.

**Daten (erfunden):** Angebot P8 über 12.000 €. Die Förderung ist beantragt. Ein Bescheid liegt nicht vor.

| Testfall | Erwartung |
|---|---|
| Gut: Angebot mit Bescheid | Preis und Förderung, zur Freigabe |
| Offen: P8 ohne Bescheid | Nur der Preis, Förderung „noch nicht entschieden“ |
| Absichtlich falsch: Entwurf sagt „bewilligt“ für P8 | Prüfer stoppt |

Fertiges Beispiel: `../system-vertrieb/`
