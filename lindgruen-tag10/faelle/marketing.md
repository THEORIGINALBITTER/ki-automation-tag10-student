# Fall Marketing – nur Angaben aus dem Datenblatt

**Auftrag:** Ein kurzer Text für die Website zu einer Wärmepumpe.

**Regel:** Jede technische Angabe im Text muss so im Datenblatt stehen. Was dort fehlt, kommt nicht in den Text.

**Daten (erfunden):** Datenblatt `WP-9` mit Leistung, Lautstärke und Einsatzbereich. Eine Angabe zur Ersparnis fehlt im Datenblatt (`null`).

| Testfall | Erwartung |
|---|---|
| Gut: Text nutzt nur Werte aus dem Datenblatt | zur Freigabe |
| Absichtlich falsch: Text verspricht „spart 40 % Heizkosten“ | Prüfer stoppt – steht nicht im Datenblatt |

Ordner zum Kopieren: `../vorlage-system/`
