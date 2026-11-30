---
url: /de/mod/line/join.md
---
# x line join

Alle Zeilen aus der Standardeingabe mit einem angegebenen Trennzeichen verbinden. Unterstützt `--noblank`, um leere Zeilen zu überspringen, sowie optionales `begin`/`end`, um jedes Element zu umschließen.


::: tip
Skripting: `join_`
:::


## Beispiele

Zeilen mit Komma und Leerzeichen verbinden.

```sh
echo -e "a\nb\nc" | x line join ", "
```

Zeilen mit Pipe-Trennzeichen verbinden.

```sh
seq 3 | x line join " | "
```

Zeilen verbinden, leere Zeilen überspringen.

```sh
echo -e "a\n\nb" | x line join --noblank ", "
```

## Verwendung

```sh
x line join
```