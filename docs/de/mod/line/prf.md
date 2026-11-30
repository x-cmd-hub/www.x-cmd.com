---
url: /de/mod/line/prf.md
---
# x line prf

Jede Zeile aus stdin mit einer Formatzeichenkette im printf-Stil formatieren und ausgeben.

## Beispiele

Jede Zeile mit "item_" Präfix versehen.

```sh
seq 3 | x line prf "item_%s\n"
```

Jede Zeile mit einem benutzerdefinierten Muster formatieren.

```sh
seq 10 10 30 | x line prf "%d -> %d\n"
```

## Verwendung

```sh
x line prf
```