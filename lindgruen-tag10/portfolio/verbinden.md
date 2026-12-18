# Mit Claude verbinden – einmal pro Rechner (Folie 7)

## Wozu?

Damit Claude Code deinen Ordner in dein Portfolioprojekt laden und von dort zurückholen kann.
Das machst du **einmal pro Rechner**. Gebaut wird weiter in OpenBot oder Claude Code.

## Das brauchst du vorher

- Claude Code ist installiert. Unter Windows: in PowerShell installieren, nicht in WSL.
- Du bist in der Lernplattform angemeldet.
- Du hast deinen Projektordner, z. B. `system-personal/` oder `beispiel-bewerbung/`.

## Schritt für Schritt

1. In der Lernplattform die Seite **„Mit Claude verbinden“** öffnen:
   `portal.futureway-akademie.de/portal/claude`
   Sie steht nicht im Menü – du findest sie als Karte auf der Seite „Arbeitsmarkt“.
2. Auf **„Befehl kopieren“** klicken. Der Befehl hat zwei Zeilen:
   `claude mcp add … futureway …` und `claude mcp login futureway`
   (Die vollständige erste Zeile steht nur auf der Seite – immer von dort kopieren.)
3. Ein Terminal **in deinem Projektordner** öffnen und den Befehl einfügen.
4. Der Browser öffnet sich: anmelden (am besten mit Passkey), dann auf **„Verbinden“** klicken.
5. Fertig. Auf diesem Rechner musst du das nie wieder tun.

## Hat es geklappt?

```
claude
/mcp
```

In der Liste steht `futureway` als verbunden. Dann geht es weiter mit Satz 1 aus `drei-saetze.md`:
„Lade dieses Projekt in mein FutureWay-Portfolio.“

## Regeln

- **Warte auf deine Gruppe.** Aus dem Kursnetz können sich nur wenige pro Minute anmelden – darum in Vierergruppen.
- **Befehl nur von der Lernplattform kopieren**, nicht aus Chats oder Mails.
- **Nichts davon in eine Datei im Projektordner schreiben.** Findet sich ein Schlüssel im Ordner, wird der ganze Upload gesperrt.

## Wenn es klemmt

Siehe `wenn-es-klemmt.md`: warten bis zur vollen Minute, `claude update`, `--no-browser`, `/mcp`.
Klappt gar nichts: weiterbauen und später hochladen – dein Ordner geht nicht verloren.
