---
name: stellen-filtern
description: Filtert Stellenanzeigen nach profil/filter.json – Muss-Wörter, Ausschluss, Ort/Remote, Gehalt, Punkte mit Grund.
---

# Stellen filtern

1. **Ausschluss zuerst:** Enthält Titel oder Anforderung ein Wort aus `ausschluss` → aussortiert, Grund nennen.
2. **Ort:** Ort in `orte` oder im `umkreis_km` – oder `remote_ok` und die Anzeige erlaubt Remote. Sonst aussortiert.
3. **Punkte** nach `punkte` vergeben. Gehalt `null` → keine Punkte für Gehalt, aber **nicht** aussortieren: „Gehalt zu klären“.
4. Zeigen ab `zeigen_ab_punkte`. Jede Zeile mit Grund.
