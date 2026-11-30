---
url: /de/mod/gpu.md
---
# x gpu

GPU-Werkzeug mit drei Modi (sum/info/stat), plattformübergreifend mit einheitlichem Ausgabeformat


::: tip
Du einen vollständigen Überblick? `x gpu` kombiniert info (Hardware-Fähigkeiten) und stat (Live-Auslastung)
:::

::: tip
Statistiken in einem Skript sammeln? `x gpu stat` gibt nur Live-Auslastung/Speicher aus, pipetauglich
:::

::: tip
Metal-Fähigkeiten, Anzeige, Bildwiederholrate? `x gpu info` enthält keine Auslastungsdaten
:::

::: tip
Unter macOS wird info standardmäßig 1 Tag zwischengespeichert; `--fresh` erzwingt ein erneutes system_profiler/ioreg
:::

::: tip
Nur die Grundlagen? `x gpu info --simple` überspringt zusätzliche Metal-API- und IOKit-Felder
:::


## Beispiele

Beispiel: Vollständige GPU-Übersicht anzeigen (info + stat)

```sh
x gpu
```

Beispiel: Nur statische GPU-Hardwareinformationen anzeigen

```sh
x gpu info
```

Beispiel: Grundlegende GPU-Informationen anzeigen

```sh
x gpu info --simple
```

Beispiel: Cache-Aktualisierung erzwingen, GPU-Informationen neu abrufen

```sh
x gpu info --fresh
```

Beispiel: Nur die Echtzeit-Auslastung der GPU anzeigen

```sh
x gpu stat
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gpu sum](/de/mod/gpu/sum.md) | Kombiniert "x gpu info" und "x gpu stat" zu einer einzigen Ausgabe (wie ein direkter Aufruf von "x gpu") |
| [x gpu info](/de/mod/gpu/info.md) | Nur statische Hardware-Informationen der GPU anzeigen — keine Auslastungsstatistiken |
| [x gpu stat](/de/mod/gpu/stat.md) | Nur Echtzeit-Auslastung der GPU und Speichernutzung anzeigen — keine Hardware-Informationen |
