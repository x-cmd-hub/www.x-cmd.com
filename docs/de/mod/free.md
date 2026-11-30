---
url: /de/mod/free.md
---
# x free

Speicherübersicht + die 10 speicherintensivsten Prozesse (standardmäßig intelligent gruppiert). Linux verwendet PSS, um doppelte Zählung von geteiltem Speicher zu vermeiden; macOS verwendet footprint für eine genaue Speichernutzung


::: tip 【Linux-Speichermodell】
Grundgleichung:

  total = used + free + buff/cache



Bedeutung der Spalten:

  total     : Physischer Gesamtspeicher

  used      : Belegter Speicher (= total - free - buff/cache)

  free      : Vollständig freier Speicher

  shared    : tmpfs/shm geteilter Speicher (Teilmenge von buff/cache, meist nicht freigebbar)

  buff/cache: Datei-Cache-Seiten (freigebbar, der gemeinsame Anteil meist nicht)

  available : Geschätzter verfügbarer Speicher (≈ free + freigebbarer Cache, vom Kernel berechnet)
:::

::: tip 【macOS-Speichermodell】
Felder der Detail-Ebene:

  hardware   : Für Hardware reserviert (= hw.memsize - hw.memsize_usable)

  wired      : Für den Kernel reserviert (= Pages wired down), nicht auslagerbar/komprimierbar

  compressed : Komprimierte Daten (= Pages occupied by compressor)

  app        : Arbeitssetz der Anwendungen (= Anonymous - purgeable)

  purgeable  : Freigebbarer Cache (= Pages purgeable)

  cache      : Datei-Cache (= File-backed pages)

  available  : Freier Speicher (= Pages free + throttled, ohne speculative)



Wichtige Identität (Detail-Ebene = vm_stat-Ebene):

  app + purgeable + cache ≈ active + inactive + spec
:::

::: tip
【Verwandte Werkzeuge】Analyse auf Prozessebene: x btop, x btm, x ps; Rohdaten: m mem, vm_stat
:::


## Beispiele

Speichernutzung anzeigen (gut lesbar)

```sh
x free
```

Ausgabe im CSV-Format (einzeilig, zur Weiterverarbeitung)

```sh
x free --csv
```

Ausgabe im TSV-Format ohne Kopfzeile

```sh
x free --tsv --no-header
```

Alle 2 Sekunden aktualisieren

```sh
x free -s 2
```

Jede Sekunde aktualisieren, 10-mal

```sh
x free -s 1 -c 10
```

Speicherübersicht + die 5 speicherintensivsten Prozesse anzeigen

```sh
x free --top 5
```

Keine Gruppierung, einzelne Prozesse anzeigen

```sh
x free --group none
```

Nach Prozessname gruppieren

```sh
x free --group cmd
```

Alle Prozesse anzeigen (ohne Begrenzung)

```sh
x free --top all
```

Nur Prozesse anzeigen, deren Name chrome enthält

```sh
x free --filter chrome
```

Mehrere Schlüsselwörter abgleichen, alle anzeigen

```sh
x free --filter "chrome|node" --top all
```

Präziser Modus, prozessübergreifende Speicher-Deduplizierung für Mehrprozessgruppen (macOS, langsamer aber genauer)

```sh
x free --precise
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x free run](/de/mod/free/run.md) | Speichernutzung anzeigen |
| [x free top](/de/mod/free/top.md) | Die speicherintensivsten Prozesse anzeigen (entspricht --top) |
