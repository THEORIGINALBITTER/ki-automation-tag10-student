# Fall Finanzen – Zahlung nur mit Bestellung und Lieferschein

**Auftrag:** Eingangsrechnungen zur Zahlung vorbereiten.

**Regel:** Eine Rechnung geht nur zur Zahlungsfreigabe, wenn es eine passende Bestellung **und** einen Lieferschein gibt.

**Daten (erfunden):** Drei Rechnungen, zwei Bestellungen, ein Lieferschein.

| Testfall | Erwartung |
|---|---|
| Gut: Rechnung mit Bestellung und Lieferschein | zur Zahlungsfreigabe an einen Menschen |
| Absichtlich falsch: Rechnung ohne Lieferschein steht auf „zahlen“ | Prüfer stoppt |

Gezahlt wird nichts. Das System bereitet nur vor.
Ordner zum Kopieren: `../vorlage-system/`
