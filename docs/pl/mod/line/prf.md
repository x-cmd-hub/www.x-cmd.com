---
url: /pl/mod/line/prf.md
---
# x line prf

Formatuje i wypisuje każdy wiersz ze standardowego wejścia, używając ciągu formatu w stylu printf.

## Przykłady

Dodaje prefiks "item_" do każdego wiersza.

```sh
seq 3 | x line prf "item_%s\n"
```

Formatuje każdy wiersz według własnego wzorca.

```sh
seq 10 10 30 | x line prf "%d -> %d\n"
```

## Użycie

```sh
x line prf
```