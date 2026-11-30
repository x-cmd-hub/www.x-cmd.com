---
url: /de/mod/ls/cookbook-1.md
---

# x ls - Verzeichnis- oder Archivinhalt ansehen

## Inhalt des aktuellen Verzeichnisses ansehen

`x ls` liefert eine interaktive App, mit der du schnell den Inhalt des aktuellen Verzeichnisses oder eines bestimmten Pfads siehst – besonders praktisch, wenn du beim Debugging häufig Verzeichnisinhalte ansehen musst.

```sh
x ls
x ls ~/.x-cmd.root
```

![x ls (1)](/de/image/mod/ls.1_1.webp)

![x ls (2)](/de/image/mod/ls.1_2.webp)

In der interaktiven App:
- Mit Tastenkürzeln kannst du schnell zwischen verschiedenen Verzeichnissen wechseln und Dateien samt ihren Basisinformationen ansehen.
- Nachdem du eine Datei oder ein Verzeichnis ausgewählt und Enter gedrückt hast, bekommst du ein Menü mit schnellen Folgeaktionen, etwa Verzeichnis wechseln oder Dateien löschen.

## Inhalt der PATH-Verzeichnisse ansehen

In manchen Fällen musst du die Verzeichnisse ansehen, die dein System über die PATH-Umgebungsvariable einbindet, um die Konfiguration der Umgebungsvariablen zu analysieren oder zu prüfen, ob Befehle korrekt ausgeführt werden.

Der folgende Befehl startet eine interaktive App, mit der du die von der PATH-Umgebungsvariable eingebundenen Verzeichnisse samt Inhalt ansehen kannst.

```sh
x ls :path
```

![x ls :path](/de/image/mod/ls.1_3.webp)

## Archivinhalt ansehen

`x ls` kann außerdem die Struktur von Archivdateien schnell ohne Entpacken auflisten – praktisch, wenn du den Inhalt eines Archivs prüfen oder feststellen willst, ob komprimierte Dateien gültig sind.

```sh
x ls :/path/<archive-name>.zip
x ls :/path/<archive-name>.tar.gz
x ls :/Users/xcmd/Download/x-cmd.zip
```

![x ls :tar](/de/image/mod/ls.1_4.webp)

::: tip
Unterstützt gängige Archivformate wie .zip, .tar.gz
:::

---
[Mehr] Mehr zum ls-Modul erfährst du auf der offiziellen x-cmd-Website - x-cmd.com/mod/ls
