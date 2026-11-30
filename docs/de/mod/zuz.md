---
url: /de/mod/zuz.md
---
# x zuz

Dieses Modul unterstützt mehrere Dekompressionsformate wie tar, gz, xz, 7z, zst, zip, bz, Z und rar (nur Dekompression). Es bevorzugt die Verwendung von Systemsoftware, lädt aber bei Bedarf automatisch die erforderliche Software (7zip, zstd usw.) herunter.


::: tip Da Komprimieren und Dekomprimieren häufig verwendet werden, stellt x-cmd außerdem zwei Aliase bereit:
- `x zuz z`  -&gt; `x z`
- `x zuz uz` -&gt; `x uz`
:::


## Beispiele

Die angegebene Datei oder den angegebenen Ordner in ein Archiv des angegebenen Formats komprimieren.

```sh
x z <file name>.<Compression format> <file or folder>
```

Das angegebene Archiv in das angegebene Verzeichnis entpacken, standardmäßig in das aktuelle Verzeichnis.

```sh
x uz <Compressed file name> <Target directory>
```

Die angegebene Datei entpacken und die Quelldatei nach dem Entpacken löschen.

```sh
x uzr <Compressed file name>
```

Listet die im Archiv test.tar.gz enthaltenen Dateien auf

```sh
x zuz ls <Compressed file name>
```
![zuz Meme-Bild](https://imgs.xkcd.com/comics/tar.png)

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x zuz z](/de/mod/zuz/z.md) | Datei komprimieren |
| [x zuz uz](/de/mod/zuz/uz.md) | Datei dekomprimieren |
| [x zuz uzr](/de/mod/zuz/uzr.md) | Datei dekomprimieren und anschließend die Originaldatei löschen |
| [x zuz ls](/de/mod/zuz/ls.md) | Inhalt der komprimierten Datei auflisten |
| [x zuz show](/de/mod/zuz/show.md) | Die von zuz unterstützten Dateiformate anzeigen |
