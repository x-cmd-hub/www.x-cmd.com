---
url: /de/mod/line/indexof.md
---
# x line indexof

Die Zeilennummer der ersten Zeile mit der Zielzeichenkette in einer Datei oder auf stdin finden.


::: tip
Skripting: `indexof_` (unterstützt den Modus `--awk`/`--sh`)
:::


## Beispiele

Zeilennummer von "hello" aus stdin finden.

```sh
x line indexof hello <<EOF hello world this is a test EOF
```

Zeilennummer von "pattern" in der Datei finden.

```sh
x line indexof pattern /path/to/file
```

## Verwendung

```sh
x line indexof
```