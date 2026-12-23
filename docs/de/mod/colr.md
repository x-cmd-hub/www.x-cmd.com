---
url: /de/mod/colr.md
---
# x colr

Der Color Finder ist ein Werkzeug zum Finden von ANSI-Farben und den zugehörigen Farbcodes. Es unterstützt sowohl 256-Farben- als auch RGB-Farbsysteme.

## Beispiele

Listet die Codes aller Farben in der 256-Farben-Palette und ihre entsprechenden Approximationsfarben

```sh
x colr
```

Eine farblich codierte Tabelle mit 8 Farben

```sh
x colr 8
```

Findet Farben, die Grün ähnlich sind

```sh
x colr ls green
```

Zeigt die Näherungsfarben für Rot

```sh
x colr --red
```

Findet Farben, die rgb(0,128,0) ähnlich sind

```sh
x colr 0,128,0
```

Findet Farben, die #008000 ähnlich sind

```sh
x colr #008000
```

Gibt Farben im Regenbogenverlauf aus, mit einem minimalen RGB-Wert von 100, einem maximalen RGB-Wert von 200 und einem Farbraumintervall von 50

```sh
x cowsay hello  | x colr rainbow --min 100 --max 200 --step 50
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x colr 8](/de/mod/colr/8.md) | Eine farblich codierte Tabelle mit 8 Farben |
| [x colr 256](/de/mod/colr/256.md) | Eine Farbcodetabelle mit 256 Farben |
| [x colr fz](/de/mod/colr/fz.md) | Listet die Codes aller Farben in der 256-Farben-Palette und ihre entsprechenden Approximationsfarben |
| [x colr ls](/de/mod/colr/ls.md) | Findet Farben, die der angegebenen 8-Farben- oder 256-Farben-Farbe ähnlich sind |
| [x colr rgb](/de/mod/colr/rgb.md) | Findet Farben, die der angegebenen RGB-Farbe ähnlich sind |
| [x colr rainbow](/de/mod/colr/rainbow.md) | Regenbogenfarbig angezeigte Ausgabeinhalte |
