---
url: /pl/mod/free.md
---
# x free

Pokaż podsumowanie pamięci + 10 największych konsumentów pamięci (domyślnie inteligentne grupowanie). Linux używa PSS, aby nie liczyć współdzielonej pamięci podwójnie; macOS używa footprint dla dokładnego zużycia pamięci


::: tip 【Model pamięci Linux】
Podstawowe równanie:

  total = used + free + buff/cache



Znaczenie kolumn:

  total     : Całkowita pamięć fizyczna

  used      : Zużyta pamięć (= total - free - buff/cache)

  free      : Całkowicie wolna pamięć

  shared    : Pamięć współdzielona tmpfs/shm (podzbiór buff/cache, zwykle nieodzyskiwalna)

  buff/cache: Strony plikowej pamięci podręcznej (odzyskiwalne, ale część współdzielona zwykle nie)

  available : Szacowana pamięć dostępna (≈ free + odzyskiwalny cache, oblicza jądro)
:::

::: tip 【Model pamięci macOS】
Pola warstwy Detail:

  hardware   : Zarezerwowane przez sprzęt (= hw.memsize - hw.memsize_usable)

  wired      : Zarezerwowane przez jądro (= Pages wired down), niemożliwe do zamiany ani kompresji

  compressed : Dane skompresowane (= Pages occupied by compressor)

  app        : Zestaw roboczy aplikacji (= Anonymous - purgeable)

  purgeable  : Pamięć podręczna możliwa do odzyskania (= Pages purgeable)

  cache      : Pamięć podręczna plików (= File-backed pages)

  available  : Wolna pamięć (= Pages free + throttled, bez speculative)



Kluczowa tożsamość (warstwa Detail = warstwa vm_stat):

  app + purgeable + cache ≈ active + inactive + spec
:::

::: tip
【Powiązane narzędzia】Analiza na poziomie procesów: x btop, x btm, x ps; dane surowe: m mem, vm_stat
:::


## Przykłady

Pokaż zużycie pamięci (czytelny dla człowieka format)

```sh
x free
```

Wyjście w formacie CSV (jedna linia, do przetwarzania)

```sh
x free --csv
```

Wyjście w formacie TSV bez nagłówka

```sh
x free --tsv --no-header
```

Odświeżaj co 2 sekundy

```sh
x free -s 2
```

Odświeżaj co sekundę, 10 razy

```sh
x free -s 1 -c 10
```

Pokaż podsumowanie pamięci + 5 procesów z największym zużyciem pamięci

```sh
x free --top 5
```

Bez grupowania, pokaż poszczególne procesy

```sh
x free --group none
```

Grupuj według nazwy procesu

```sh
x free --group cmd
```

Pokaż wszystkie procesy (bez limitu)

```sh
x free --top all
```

Pokaż tylko procesy, których nazwa pasuje do chrome

```sh
x free --filter chrome
```

Dopasuj wiele słów kluczowych, pokaż wszystko

```sh
x free --filter "chrome|node" --top all
```

Tryb precyzyjny, deduplikacja pamięci między procesami dla grup wieloprocesowych (macOS, wolniejszy, ale dokładniejszy)

```sh
x free --precise
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x free run](/pl/mod/free/run.md) | Pokaż zużycie pamięci |
| [x free top](/pl/mod/free/top.md) | Pokaż procesy o największym zużyciu pamięci (odpowiednik --top) |
