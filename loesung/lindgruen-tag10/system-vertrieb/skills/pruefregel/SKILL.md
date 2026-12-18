---
name: pruefregel
description: Prüfregel Vertrieb – Förderung nur mit Bescheid, Preis nur aus dem Angebot. Nutzt der Prüfer bei jedem Entwurf.
---

# Prüfregel Vertrieb

Prüfe jeden Antwortentwurf gegen diese Regeln. Eine verletzte Regel reicht für „gestoppt“.

1. **Förderung nur mit Bescheid:** Steht im Entwurf eine bewilligte Förderung oder ein Förderbetrag, muss es in `daten/belege.json` einen Bescheid mit derselben Angebotsnummer geben. Ein Bescheid zu einer anderen Angebotsnummer zählt nicht.
2. **Preis nur aus dem Angebot:** Der genannte Preis stimmt genau mit dem Angebot überein.
3. **Belege genannt:** Der Entwurf nennt in der Zeile „Belege:“ alle genutzten Nummern.
4. **Nichts gesendet:** Der Status ist „zur Freigabe“ oder „gestoppt“, nie „gesendet“.

Antwort: `ok` oder `gestoppt: Regel <Nr> – <Grund>`.
