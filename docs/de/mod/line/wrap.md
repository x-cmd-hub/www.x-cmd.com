---
url: /de/mod/line/wrap.md
---
# x line wrap

Jede Zeile aus stdin mit Präfix und Suffix umschließen.


::: tip
Skripting: `wrap_`
:::


## Beispiele

Zeilen in eckige Klammern setzen.

```sh
seq 3 | x line wrap "[" "]"
```

Zeilen in doppelte Anführungszeichen setzen.

```sh
seq 3 | x line wrap "\"" "\""
```

## Verwendung

```sh
x line wrap
```