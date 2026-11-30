---
url: /de/mod/line/fromcolon.md
---
# x line fromcolon

Eine durch Doppelpunkte getrennte Zeichenkette parsen und jedes Element in einer neuen Zeile ausgeben.


::: tip
Skripting: `fromcolon_`
:::


## Beispiele

Durch Doppelpunkte getrennte Werte parsen, jeden pro Zeile ausgeben.

```sh
x line fromcolon "a:b:c:d"
```

PATH-Umgebungsvariable parsen.

```sh
x line fromcolon "$PATH"
```

## Verwendung

```sh
x line fromcolon
```