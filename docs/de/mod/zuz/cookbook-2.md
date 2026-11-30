---
url: /de/mod/zuz/cookbook-2.md
---

# x zuz (2) - Archive verschiedenster Formen einfach entpacken

## Archive in das aktuelle Verzeichnis entpacken

`x uz` ist eine Kurzform des Befehls `x zuz decompress`: Er entpackt Archive in das aktuelle Verzeichnis oder in ein angegebenes Verzeichnis. So kannst du Dateien ganz bequem entpacken, ohne dich um das konkrete Format oder das Entpackwerkzeug kümmern zu müssen.

Zum Beispiel ein `zip`-Archiv entpacken und seinen Inhalt in das aktuelle Verzeichnis extrahieren:

```sh
x uz gh_2.67.0_windows_amd64.zip
```

<!-- [image] Ausgabe des Befehls x uz beim Entpacken in das aktuelle Verzeichnis -->
![x uz 1](/de/image/mod/zuz.2_1.webp)

Egal welches Archivformat: `x uz` wählt anhand der Dateiendung automatisch das passende Entpackverfahren aus.

## Archive in ein angegebenes Verzeichnis entpacken

`x uz` unterstützt das Entpacken in ein angegebenes Verzeichnis; gib einfach den Pfad des Zielverzeichnisses an.

Zum Beispiel ein `zip`-Archiv entpacken und seinen Inhalt in das Verzeichnis `./gh` extrahieren:

```sh
x uz gh_2.67.0_windows_amd64.zip ./gh
```

<!-- [image] Ausgabe des Befehls x uz beim Entpacken in ein angegebenes Verzeichnis -->
![x uz 2](/de/image/mod/zuz.2_2.webp)

Wenn das Verzeichnis `./gh` noch nicht existiert, legt `x uz` es automatisch an, damit die Dateien korrekt an der gewünschten Stelle entpackt werden.

## Archive entpacken und das Archiv danach löschen

Manchmal möchtest du das Archiv nach dem Entpacken automatisch löschen, um Speicherplatz zu sparen. Der Befehl `x uzr` (Kurzform für `x zuz uzr`) hilft dabei.

Zum Beispiel ein `zip`-Archiv entpacken und es danach automatisch löschen:

```sh
x uzr gh_2.67.0_windows_amd64.zip
```

<!-- [image] Ausgabe des Befehls x uzr -->
![x uzr](/de/image/mod/zuz.2_3.webp)

Das ist besonders praktisch, wenn du viele temporäre Archive oder automatisierte Aufgaben verarbeitest – vor allem bei großen Dateien oder häufigem Entpacken spart das effektiv Speicherplatz.

---
[Mehr] Weitere Informationen zum Modul zuz findest du auf der offiziellen x-cmd-Website - x-cmd.com/mod/zuz
