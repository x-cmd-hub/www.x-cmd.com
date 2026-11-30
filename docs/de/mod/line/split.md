---
url: /de/mod/line/split.md
---
# x line split

Eine Zeichenkette an einem angegebenen Trennzeichen splitten und jedes Element in einer neuen Zeile ausgeben.


::: tip
Skripting: `split_`
:::


## Beispiele

Durch Semikolons getrennte Zeichenkette splitten.

```sh
x line split ";" "a;b;c"
```

An einem mehrzeichen Trennzeichen splitten.

```sh
x line split "::" "one::two::three"
```

## Verwendung

```sh
x line split
```