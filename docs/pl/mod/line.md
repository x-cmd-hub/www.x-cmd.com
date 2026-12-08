---
url: /pl/mod/line.md
---
# x line

Funkcje do operacji na wierszach


::: tip
Większość podpoleceń ma wariant z sufiksem `_`, który zapisuje wynik w zmiennej `x_` na potrzeby skryptów (np. `join_`, `count_`, `indexof_`).
:::

::: tip
`x uni`, `x uno`, `x duo` to skróty dla `x line uni`, `x line uno`, `x line duo`. To operacje zbiorowe na wierszach.
:::

::: tip
Rodziny `from` i `split` korzystają z czystego shella, aby uniknąć zewnętrznych poleceń. Dla dużych ciągów lepiej użyj `tr`.
:::


## Przykłady

Usuń zduplikowane wiersze (jak `sort | uniq`, ale szybciej).

```sh
{ seq 1 3; seq 3 1; } | x line uni
```

Połącz wiersze separatorem.

```sh
seq 5 | x line join ", "
```

Owiń każdy wiersz prefiksem i sufiksem.

```sh
seq 3 | x line wrap "[" "]"
```

Formatuj każdy wiersz wzorcem w stylu printf.

```sh
seq 3 | x line prf "item_%s\n"
```

Wypisz każdy argument w nowej linii.

```sh
x line prln a b c
```

Grupuj wiersze parami (wyjście: pair 1 2, pair 3 4, pair 5 6).

```sh
seq 6 | x line args -n 2 'echo pair $1 $2'
```

Filtruj wiersze pasujące do wzorców.

```sh
seq 10 | x line minus 3 5 7
```

Rozdziel ciąg rozdzielony dwukropkami na wiersze.

```sh
x line from "$PATH"
```

Podziel ciąg według niestandardowego separatora.

```sh
x line split ";" "a;b;c"
```

Znajdź numer wiersza pierwszego dopasowania.

```sh
x line indexof pattern file.txt
```

Policz wiersze w plikach.

```sh
x line count LICENSE .gitignore
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x line uni](/pl/mod/line/uni.md) | Usuń duplikaty ze standardowego wejścia i wypisz tylko pierwsze wystąpienie. Używa zbioru dla wyszukiwania w O(1), szybciej niż `sort | uniq`. |
| [x line duo](/pl/mod/line/duo.md) | Znajdź i wypisz zduplikowane wiersze ze standardowego wejścia, zachowując kolejność ich drugiego wystąpienia. Obsługuje `-f field` do sprawdzania konkretnego pola oraz `-s separator` jako niestandardowy separator pól. |
| [x line uno](/pl/mod/line/uno.md) | Znajdź i wypisz unikalne wiersze ze standardowego wejścia, zachowując kolejność ich pierwszego wystąpienia. |
| [x line join](/pl/mod/line/join.md) | Połącz wszystkie wiersze ze standardowego wejścia wskazanym separatorem. Obsługuje `--noblank` do pomijania pustych wierszy oraz opcjonalne `begin`/`end` do otaczania każdego elementu. |
| [x line wrap](/pl/mod/line/wrap.md) | Otocz prefiksem i sufiksem każdy wiersz ze standardowego wejścia. |
| [x line count](/pl/mod/line/count.md) | Liczy wiersze ze standardowego wejścia lub plików, jak `wc -l`, ale wypisuje tylko liczbę. |
| [x line prf](/pl/mod/line/prf.md) | Formatuje i wypisuje każdy wiersz ze standardowego wejścia, używając ciągu formatu w stylu printf. |
| [x line prln](/pl/mod/line/prln.md) | Wypisuje argumenty w osobnych wierszach. |
| [x line minus](/pl/mod/line/minus.md) | Filtruje wiersze ze standardowego wejścia, usuwając te pasujące do podanych wzorców. |
| [x line args](/pl/mod/line/args.md) | Grupuje wiersze ze standardowego wejścia w partie po n wierszy i przetwarza każdą partię funkcją powłoki. |
| [x line arg1](/pl/mod/line/arg1.md) | Przekazuje każdy wiersz ze standardowego wejścia jako $1 do funkcji powłoki, po jednym wierszu. |
| [x line from](/pl/mod/line/from.md) | Parsuje ciąg rozdzielony i wypisuje każdy element w nowym wierszu. Automatycznie wykrywa dwukropek, przecinek lub spację jako separator. |
| [x line fromcomma](/pl/mod/line/fromcomma.md) | Przetwórz ciąg rozdzielony przecinkami i wypisz każdy element w osobnym wierszu. |
| [x line fromcolon](/pl/mod/line/fromcolon.md) | Przetwórz ciąg rozdzielony dwukropkami i wypisz każdy element w osobnym wierszu. |
| [x line fromeq](/pl/mod/line/fromeq.md) | Przetwórz ciąg rozdzielony znakami równości i wypisz każdy element w osobnym wierszu. Przydatne do parsowania par `key=value`, np. zmiennych środowiskowych. |
| [x line split](/pl/mod/line/split.md) | Podziel ciąg według określonego separatora i wypisz każdy element w osobnym wierszu. |
| [x line indexof](/pl/mod/line/indexof.md) | Znajdź numer wiersza, w którym w pliku lub na standardowym wejściu po raz pierwszy występuje szukany ciąg. |
| [x line contain](/pl/mod/line/contain.md) | Sprawdza, czy plik lub standardowe wejście zawiera szukany ciąg, zwraca 0, jeśli znaleziono. |
