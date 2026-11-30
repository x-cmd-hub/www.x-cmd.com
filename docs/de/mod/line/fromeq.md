---
url: /de/mod/line/fromeq.md
---
# x line fromeq

Eine durch Gleichheitszeichen getrennte Zeichenkette parsen und jedes Element in einer neuen Zeile ausgeben. Nützlich zum Parsen von `key=value`-Paaren wie Umgebungsvariablen.


::: tip
Skripting: `fromeq_`
:::


## Beispiele

Durch Gleichheitszeichen getrennte Zeichenkette parsen, jede Komponente pro Zeile ausgeben.

```sh
x line fromeq "a=b=c"
```

Umgebungsvariable parsen (z. B. HOME=/home/user).

```sh
x line fromeq "$HOME"
```

## Verwendung

```sh
x line fromeq
```