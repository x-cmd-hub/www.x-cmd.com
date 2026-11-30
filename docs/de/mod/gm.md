---
url: /de/mod/gm.md
---
# x gm

GraphicsMagick ist ein leistungsstarkes Bildverarbeitungswerkzeug, ähnlich wie ImageMagick.

Dieses Modul soll Benutzern hauptsächlich dabei helfen, graphicsmagick in einer Umgebung ohne graphicsmagick schnell mit pixi zu installieren und zu verwenden.

Informationen zu pixi finden Sie unter https://prefix.dev/ oder über 'x pixi --help'.

## Beispiele

Ein jpg-Bild in das PNG-Format konvertieren

```sh
x gm convert test.jpg test.png
```

Die Größe eines Bildes auf eine neue Breite ändern

```sh
x gm convert -resize 300 test.jpg resize-test.jpg
```

Die von convert unterstützten Formate anzeigen

```sh
x gm convert -list formats
```

Äquivalent zum Befehl `gm -help`

```sh
x gm -- -help
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gm --](/de/mod/gm/--.md) | Den Befehl 'gm' direkt ausführen |
