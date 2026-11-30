---
url: /de/mod/last.md
---
# x last

Erweiterter Befehl `last` mit mehreren Ausgabeformaten und Filterfunktionen.

Zeigt An- und Abmeldeaufzeichnungen, Systemneustarts und Sitzungsdauer.

Unterstützt CSV-, JSON-, interaktive UI- und Baumansichtformate.



Im TTY-Modus verwenden --all und --login einen interaktiven Auswahlhelfer zur einfachen Auswahl.

## Beispiele

Interaktive Ansicht (TTY-Standard) / CSV-Format (per Pipe)

```sh
x last
```

Anmeldeaufzeichnungen im JSON-Format ausgeben

```sh
x last --json
```

Anmeldeaufzeichnungen im CSV-Format ausgeben

```sh
x last --csv
```

Nur Systemneustart-Aufzeichnungen anzeigen

```sh
x last --reboot
```

Baumansicht der Anmeldeaufzeichnungen (nach Neustart gruppiert)

```sh
x last --tree
```

Nur Benutzer-Anmeldeaufzeichnungen anzeigen (Neustarts ausgeschlossen)

```sh
x last --login
```

## Verwendung

```sh
x last
```