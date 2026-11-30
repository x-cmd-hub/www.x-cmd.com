---
url: /de/mod/line/from.md
---
# x line from

Eine durch Trennzeichen getrennte Zeichenkette zerlegen und jedes Element in einer neuen Zeile ausgeben. Erkennt Doppelpunkt, Komma oder Leerzeichen automatisch als Trenner.


::: tip
Skripting: `from_`
:::


## Beispiele

Parse durch Doppelpunkte getrennte Zeichenkette.

```sh
x line from "a:b:c"
```

Parse durch Kommas getrennte Zeichenkette.

```sh
x line from "a,b,c"
```

## Verwendung

```sh
x line from
```