---
url: /de/mod/ascii.md
---
# x ascii

Das ascii-Modul ist für die Bewältigung von Aufgaben rund um ASCII konzipiert, etwa das Nachschlagen der ASCII-Codetabelle sowie die Darstellung von Zeichen, Bildern und künstlerischem Feuerwerk in ASCII-Kunst.

Abgesehen vom Unterbefehl table, der in Shell/AWK implementiert ist, verwenden alle übrigen Befehle pkg oder npm, um on demand zu laden und auszuführen; cfont und map verwenden beispielsweise auf npm gehostete Module und werden über deno mit minimalen Rechten on demand geladen und ausgeführt.

## Beispiele

Beispiel: ASCII-Codetabelle anzeigen

```sh
x ascii table
```

Beispiel: ASCII-Codes für Kleinbuchstaben anzeigen

```sh
x ascii table lower
```

Beispiel: ASCII-Code für Strg-A anzeigen

```sh
x ascii table ^A
```

Beispiel: Zeichen für Hex 0x41 anzeigen

```sh
x ascii table 0x41
```

Beispiel: 'x-cmd' in ASCII-Kunst umwandeln

```sh
x ascii cfont x-cmd
```

Beispiel: ASCII-Kunst mit Rot-Blau-Verlauf erstellen

```sh
x ascii cfont x-cmd -g red,blue
```

Beispiel: Text mit rotem Hintergrund zentrieren

```sh
x ascii cfont x-cmd -a center -b red
```

Beispiel: ASCII-Feuerwerksanimation Demo 1 anzeigen

```sh
x ascii firework -d 1
```

Beispiel: ASCII-Liniendiagramm für 1-10 zeichnen

```sh
seq 1 10 | x ascii graph
```

Beispiel: ASCII-Weltkarte im Terminal anzeigen

```sh
x ascii map
```

Beispiel: Bild in ASCII-Kunst umwandeln

```sh
x ascii imagec photo.jpg
```

Beispiel: Mermaid-Diagramm im Terminal rendern

```sh
x ascii mermaid
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x ascii table](/de/mod/ascii/table.md) | Die ASCII-Codetabelle nachschlagen |
| [x ascii cfonts](/de/mod/ascii/cfonts.md) | Eine Zeichenkette in ASCII-Kunst umwandeln |
| [x ascii imagec](/de/mod/ascii/imagec.md) | Ein Bild mit ascii-image-converter in ASCII-Kunst umwandeln |
| [x ascii map](/de/mod/ascii/map.md) | Die Weltkarte ansehen |
| [x ascii graph](/de/mod/ascii/graph.md) | Ein ASCII-Liniendiagramm zeichnen |
| [x ascii mermaid](/de/mod/ascii/mermaid.md) | Mermaid-Diagramme im Terminal darstellen |
| [x ascii firework](/de/mod/ascii/firework.md) | firework-rs herunterladen und ausführen, um ASCII-Kunst-Feuerwerk zu simulieren (Esc drücken, um das Programm zu beenden) |
