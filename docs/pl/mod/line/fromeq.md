---
url: /pl/mod/line/fromeq.md
---
# x line fromeq

Przetwórz ciąg rozdzielony znakami równości i wypisz każdy element w osobnym wierszu. Przydatne do parsowania par `key=value`, np. zmiennych środowiskowych.


::: tip
Skryptowanie: `fromeq_`
:::


## Przykłady

Przetwórz ciąg rozdzielony znakami równości, każdy element wypisz w osobnym wierszu.

```sh
x line fromeq "a=b=c"
```

Przetwórz zmienną środowiskową (np. HOME=/home/user).

```sh
x line fromeq "$HOME"
```

## Użycie

```sh
x line fromeq
```