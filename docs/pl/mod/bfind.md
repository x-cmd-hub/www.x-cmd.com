---
url: /pl/mod/bfind.md
---
# x bfind

Przeszukiwanie wszerz dzielące reguły przycinania z x find, najpierw płytkie wyniki, idealne do stopniowego odkrywania


::: tip
Dzieli ten sam trójwymiarowy model przycinania z x find: (1) ukryte katalogi, (2) szumy projektu, (3) katalogi platformowe HOME. Szczegóły w x find --help.
:::

::: tip
Domyślna głębokość to 3. Aby przeszukiwać głębiej, użyj --depth. W projektach git lepiej używać git ls-files i git grep.
:::


## Przykłady

Przeszukiwanie BFS bieżącego katalogu (domyślnie 3 poziomy)

```sh
x bfind .
```

Przeszukiwanie 5 poziomów

```sh
x bfind --depth 5 .
```

Pokaż wszystkie wyniki

```sh
x bfind --all .
```

Wyklucz vendor i target, znajdź pliki .go

```sh
x bfind --prune vendor:target -- . -name "*.go"
```

Przeszukiwanie HOME, wyłącz przycinanie HOME

```sh
x bfind --no-homeprune ~
```

Wszystkie trzy wymiary wyłączone, surowy find (tryb BFS)

```sh
x bfind --unhide-all --reset-prune --no-homeprune -- .
```

Przekształcić wyjście find w DFS na kolejność BFS

```sh
find . -name "*.go" | x bfind --dfs2bfs
```

Przestaw wyniki x find według głębokości

```sh
x find . -type f | x bfind --dfs2bfs
```

Wypisuj pliki znalezione przez grep, najpierw płytkie

```sh
grep -rl "TODO" . | x bfind --dfs2bfs
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x bfind --dfs2bfs](/pl/mod/bfind/--dfs2bfs.md) | Przestaw ścieżki DFS ze stdin na kolejność BFS |
