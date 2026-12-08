---
url: /pl/mod/line/join.md
---
# x line join

Połącz wszystkie wiersze ze standardowego wejścia wskazanym separatorem. Obsługuje `--noblank` do pomijania pustych wierszy oraz opcjonalne `begin`/`end` do otaczania każdego elementu.


::: tip
Skryptowanie: `join_`
:::


## Przykłady

Połącz wiersze przecinkiem i spacją.

```sh
echo -e "a\nb\nc" | x line join ", "
```

Połącz wiersze separatorem pipe.

```sh
seq 3 | x line join " | "
```

Połącz wiersze, pomijając puste wiersze.

```sh
echo -e "a\n\nb" | x line join --noblank ", "
```

## Użycie

```sh
x line join
```