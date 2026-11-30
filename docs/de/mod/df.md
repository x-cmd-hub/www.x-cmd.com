---
url: /de/mod/df.md
---
# x df

Erweiterter Befehl `df`, der die Ausgabe von `df` und `mount` kombiniert.

Unterstützt mehrere Ausgabeformate: TUI-App, CSV, TSV und Rohdaten.



Plattformspezifische Spalten:
- Linux/Windows: Dateisystem, Typ, Größe, Belegt, Verfügbar, Belegung %, Mounted_path, Mounted_attr
- macOS: Dateisystem, Typ, Größe, Belegt, Verfügbar, Kapazität, iused, ifree, %iused, Mounted_path, Mounted_attr


::: tip Standardverhalten (--auto):
- TTY: Interaktive TUI
- Geleitet: TSV-Format
:::


## Beispiele

Interaktive Ansicht (TTY) oder TSV-Ausgabe (geleitet)

```sh
x df
```

Festplattenbelegung mit TUI-App ansehen

```sh
x df --app
```

Festplatteninformationen im CSV-Format ausgeben

```sh
x df --csv
```

Festplatteninformationen im TSV-Format ausgeben

```sh
x df --tsv
```

Größen in rein numerischer Form anzeigen (keine Einheitenumrechnung)

```sh
x df --numeric
```

## Verwendung

```sh
x df
```