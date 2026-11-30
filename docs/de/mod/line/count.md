---
url: /de/mod/line/count.md
---
# x line count

Zeilen aus stdin oder Dateien zählen, wie `wc -l`, gibt aber nur die Zahl aus.


::: tip
Skripting: `count_`
:::


## Beispiele

Zeilen in mehreren Dateien zählen (gibt die Gesamtzahl aus).

```sh
x line count LICENSE .gitignore
```

Zeilen aus stdin zählen.

```sh
x line count <LICENSE
```

## Verwendung

```sh
x line count
```