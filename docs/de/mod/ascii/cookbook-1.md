---
url: /de/mod/ascii/cookbook-1.md
---

# x ascii - ASCII-Arte und Werkzeuge

Das Modul `x ascii` stellt eine Reihe von Befehlen für Aufgaben rund um ASCII bereit: die ASCII-Tabelle abfragen, ASCII-Arte-Text erzeugen, Bilder in ASCII-Arte umwandeln, ASCII-Liniendiagramme zeichnen, Mermaid-Diagramme rendern und ASCII-Feuerwerk simulieren.

## ASCII-Tabelle abfragen

Mit dem Unterbefehl `table` fragst du die ASCII-Tabelle ab. Der Befehl unterstützt mehrere Ausgabeformate und kann nach Bedarf bestimmte Zeichenbereiche filtern.

::::ul
::: li ASCII-Tabelle als CSV ausgeben

```bash
# ASCII-Tabelle im CSV-Format ausgeben
x ascii table --csv
```

:::
::: li Codes der Kleinbuchstaben auflisten

```bash
# ASCII-Codes aller Kleinbuchstaben auflisten
x ascii table lower
```

:::
::: li Ctrl-A nachschlagen

```bash
# ASCII-Code für Ctrl-A zurückgeben
x ascii table ^A
```

:::
::: li `0x11` nachschlagen

```bash
# ASCII-Code für 0x11 zurückgeben
x ascii table 0x11
```

:::
::::

## ASCII-Arte-Text erzeugen

Der Unterbefehl `cfonts` (oder `cfont`) verwandelt Text in ASCII-Arte. Schriftart, Farben, Hintergrundfarben und Textausrichtung lassen sich frei wählen.

::::ul
::: li `x-cmd` als ASCII-Arte darstellen

```bash
# Die Zeichenkette "x-cmd" in ASCII-Arte umwandeln
x ascii cfont x-cmd
```

:::
::: li Farbverlauf `red,blue`

```bash
# "x-cmd" mit rot-blauem Farbverlauf in ASCII-Arte umwandeln
x ascii cfont x-cmd -g red,blue
```

:::
::: li Roter Hintergrund, zentriert

```bash
# "x-cmd" mit rotem Hintergrund und zentrierter Ausrichtung in ASCII-Arte umwandeln
x ascii cfont x-cmd -a center -b red
```

:::
::::

## Bild in ASCII-Arte umwandeln

Der Unterbefehl `imagec` nutzt `ascii-image-converter`, um Bilder in ASCII-Arte umzuwandeln. Den Pfad zur Bilddatei gibst du als Argument an.

::::ul
::: li Bild in ASCII-Arte umwandeln

```bash
# Bild in ASCII-Arte umwandeln (<image_path> durch deinen Pfad ersetzen)
x ascii imagec <image_path>
```

:::
::::

::: tip
Bitte ersetze `<image_path>` durch den tatsächlichen Pfad deiner Bilddatei. Gängige Formate wie PNG, JPG und GIF werden unterstützt.
:::

## ASCII-Liniendiagramme zeichnen

Der Unterbefehl `graph` zeichnet ASCII-Liniendiagramme auf Basis der Eingabedaten. Die Eingabedaten sind üblicherweise eine Spalte von Werten, etwa erzeugt mit dem Befehl `seq`.

::::ul
::: li Einfaches ASCII-Liniendiagramm

```bash
# Ein einfaches ASCII-Liniendiagramm zeichnen
seq 1 10 | x ascii graph
```

:::
::::

## Mermaid-Diagramme rendern

Der Unterbefehl `mermaid` erlaubt das Rendern von Mermaid-Diagrammen im Terminal. Du musst den Mermaid-Code als Eingabe übergeben.

::: tip
Mermaid-Code wird üblicherweise per Pipe an den Befehl übergeben, zum Beispiel:
```bash
echo 'graph TD; A-->B;' | x ascii mermaid
```
:::

## ASCII-Feuerwerk simulieren

Der Unterbefehl `firework` lädt `firework-rs` herunter und führt es aus, um ASCII-Feuerwerk zu simulieren. Du kannst verschiedene Demo-Effekte wählen.

::::ul
::: li Feuerwerk-Demo 1

```bash
# ASCII-Feuerwerk mit Demo 1 anzeigen
x ascii firework -d 1
```

:::
::::

::: warning
Drücke `esc`, um das Feuerwerkprogramm zu beenden
:::

## Zusammenfassung

Das Modul `x ascii` bietet eine reichhaltige Werkzeugauswahl, mit der du verschiedene ASCII-Artewerke leicht erstellen und verarbeiten kannst. Von der einfachen Abfrage von ASCII-Codes über die komplexe Bildumwandlung bis zur Feuerwerksimulation bietet das Modul komfortable Kommandozeilenschnittstellen.

Besuche [https://x-cmd.com/mod/ascii](https://x-cmd.com/mod/ascii) für weitere Informationen.
