---
url: /de/mod/colr/cookbook-1.md
---


# x colr: Dein Terminal-Farbassistent

`x colr` ist ein leistungsfähiges Kommandozeilenwerkzeug, mit dem du ganz leicht Farben im Terminal findest und verwendest. Es unterstützt mehrere Farbsysteme, darunter 8 Farben, 256 Farben und RGB, und bietet verschiedene Funktionen, die dir helfen, die richtigen Farben zu finden und unterschiedlich darzustellen.

## Schnellstart

Der Umgang mit `x colr` ist denkbar einfach. Die einfachste Verwendung ist, `x colr` direkt auszuführen – das listet alle Farben der Palette mit 256 Farben mitsamt ihren Codes und den ungefähren Farbtönen auf.

```bash
x colr
```

Du möchtest die Palette mit 8 Farben ansehen? Führe einfach aus:

```bash
x colr 8
```

## Ähnliche Farben finden

Die Stärke von `x colr` liegt darin, anhand der von dir angegebenen Farbnamen oder -codes ähnliche Farben zu finden. Zum Beispiel, um Farben zu finden, die dem Grün ähneln:

```bash
x colr ls green
```

Du kannst auch RGB-Farbcodes verwenden:

```bash
x colr rgb(0, 128, 0)  # Oder hex #008000 verwenden
```

Alternativ kannst du Hex-Farbcodes direkt eingeben:

```bash
x colr #008000
```


## Fortgeschrittene Nutzung: Regenbogeneffekte und eigene Bereiche

`x colr` unterstützt außerdem die Erzeugung von regenbogenfarbener Ausgabe und erlaubt es dir, Farbbereiche und Schrittweiten anzupassen:

```bash
x colr rainbow --min 100 --max 200 --step 50
```

Damit wird eine Regenbogen-Ausgabe mit minimalem RGB-Wert 100, maximalem RGB-Wert 200 und Schrittweite 50 erzeugt. Du kannst die Parameter `--min`, `--max` und `--step` nach Bedarf anpassen. Der Parameter `--color` legt fest, ob True Color oder 256 Farben verwendet werden. Mit dem Parameter `--norand` lässt sich die zufällige Farbgenerierung abschalten.


## Voreingestellte Farbschemata

`x colr` bringt einige voreingestellte Farbschemata mit, zum Beispiel:

::::ul
::: li **`--blue`**: Zeigt ungefähre Farben für Blau, Cyan und Türkis
:::
::: li **`--pink`**: Zeigt ungefähre Farben für Violett, Rosa und Magenta
:::
::: li **`--purple`**: Zeigt ungefähre Farben für Blau, Violett und Magenta
:::
::: li **`--red`**: Zeigt ungefähre Farben für Rot, Bordeaux und Rosa
:::
::: li **`--yellow`**: Zeigt ungefähre Farben für Gelb und Orange
:::
::: li **`--green`**: Zeigt ungefähre Farben für Grün, Petrol, Oliv und Limette
:::
::: li **`--gray`**: Zeigt ungefähre Farben für Grau
:::
::: li **`--black`**: Zeigt ungefähre Farben für Grau und Schwarz
:::
::: li **`--white`**: Zeigt ungefähre Farben für Grau und Weiß
:::
::::


Zum Beispiel, um die ungefähren Farben für Rot anzuzeigen:

```bash
x colr --red
```


## Zusammenfassung

`x colr` ist ein leistungsfähiges Farbwerkzeug, das dir hilft, Farben im Terminal mühelos zu handhaben. Ob beim Finden ähnlicher Farben, beim Erzeugen von Regenbogeneffekten oder beim Verwenden voreingestellter Farbschemata – `x colr` erfüllt deine Anforderungen und macht dein Terminal farbenfroher. Probiere es aus, du wirst es in Shell-Skripten und Terminal-Anwendungen sehr nützlich finden.
