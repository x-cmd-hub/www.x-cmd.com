---
url: /pl/mod/df/cookbook-1.md
---

# x df - Twój mistrz zarządzania miejscem na dysku

W codziennej administracji systemami Linux lub macOS polecenie `df` (disk free) to nasz podstawowy asystent do sprawdzania zajętości systemu plików. Czasem jednak chcemy nie tylko wiedzieć, ile miejsca jest zajęte, ale też rozumieć atrybuty montowania tych partycji. Wchodzi w grę polecenie `x df` — sprytnie łączy ono wyjście tradycyjnego polecenia `df` z poleceniem `mount`, dając Ci bardziej kompletny i czytelny widok informacji o dyskach.

`x df` nie tylko poprawia prezentację informacji, ale też obsługuje kilka formatów wyjścia, w tym interaktywne aplikacje TUI, formaty CSV i TSV oraz surowe wyjście `df`. Przyjrzyjmy się razem jego potężnym możliwościom!

## Sprytne zachowanie domyślne: `x df`

Gdy uruchomisz `x df` bezpośrednio, pokazuje swoją „sprytną" stronę:

:::: ul
::: li **Stdout jest TUI**
Uruchamia interaktywne TUI do przeglądania partycji: system plików, typ, rozmiar, zajętość, **Mounted_path**, **Mounted_attr** i nie tylko.
:::
::: li **Stdout jest przekierowany lub trafia do potoku**
Domyślnie używa TSV, aby ułatwić skrypty i dalsze przetwarzanie tekstu.
:::
::::

```sh
x df
```

Główną zaletą tego polecenia jest to, że nie jest to jedynie prosta otoczka wokół `df`. Dodatkowo wykonuje polecenie `mount`, parsuje jego wyjście i wyraźnie dopisuje do wyników opcje montowania (takie jak `rw`, `noatime`, `nodiratime` itd.) dla każdej partycji, dając Ci jasny obraz właściwości partycji.

![df.1_1](/pl/image/mod/df.1_1.webp)

::: tip
**Opis nagłówków:**
W różnych systemach operacyjnych nagłówki wypisywane przez `x df` nieco się różnią, aby pasowały do charakterystyki ich własnych poleceń `df`:

- **Linux / Windows:** `Filesystem, Type, Size, Used, Avail, Use%, Mounted_path, Mounted_attr`
- **macOS:** `Filesystem, Type, Size, Used, Avail, Capacity, iused, ifree, %iused, Mounted_path, Mounted_attr`
:::

## Wyjście w formacie CSV: `x df --csv`

Dla użytkowników, którzy muszą zaimportować informacje o dyskach do arkuszy kalkulacyjnych (takich jak Excel, Google Sheets, LibreOffice Calc) albo użyć ich jako wejścia dla innych programów przetwarzających dane, format CSV (Comma-Separated Values) jest bez wątpienia najlepszym wyborem.

Polecenie `x df --csv` pozwala łatwo uzyskać informacje o partycjach dysku oddzielone przecinkami. Każdy wiersz reprezentuje jedną partycję, pola są oddzielone przecinkami i zawierają dodatkowe atrybuty montowania dostarczone przez polecenie `mount`.

```sh
x df --csv
```

![df.1_2](/pl/image/mod/df.1_2.webp)

Dzięki temu analiza danych i generowanie raportów stają się wyjątkowo proste.

## Wyjście w formacie TSV: `x df --tsv`

Format TSV (Tab-Separated Values) to kolejny popularny format wymiany danych w zwykłym tekście, szczególnie popularny w narzędziach wiersza poleceń i skryptach, ponieważ zwykle lepiej radzi sobie z wartościami pól zawierającymi przecinki.

Polecenie `x df --tsv` wypisuje informacje o dysku oddzielone tabulatorami. Jak wspomniano wcześniej, to jest również format domyślny, gdy `x df` wypisuje wyniki do środowisk niebędących terminalem.

```sh
x df --tsv
```

![df.1_3](/pl/image/mod/df.1_3.webp)

Ten format świetnie nadaje się do dalszego przetwarzania standardowymi narzędziami uniksowymi, takimi jak `awk`, `cut`, `sort` itd.

## Wyjście surowych danych: `x df --raw`

Czasem potrzebujesz najbardziej surowego wyjścia z polecenia `df` w systemie, ale w jakiejś podstawowej organizacji, na przykład posortowanego według nazwy systemu plików. Opcja `x df --raw` jest stworzona dokładnie w tym celu.

Wykonuje wbudowane w system polecenie `df` (w Linuksie zwykle `df -aTh`, w macOS `df -aYkh`, chyba że użyto opcji `--numeric`), a następnie sortuje jego wyjście (z wyjątkiem wiersza nagłówka).

```sh
x df --raw
```

![df.1_4](/pl/image/mod/df.1_4.webp)

Ta opcja daje Ci czyste, posortowane podstawowe wyjście `df`, wygodne do własnej analizy albo do szybkiego spojrzenia na surowe dane.

---

`x df` znacząco podnosi naszą zdolność oglądania i zarządzania miejscem na dysku, integrując informacje z `df` i `mount` oraz udostępniając elastyczne opcje wyjścia. Niezależnie od tego, czy chodzi o interaktywne przeglądanie, automatyzację skryptami czy import danych do analizy, `x df` może dać wygodne i wydajne rozwiązania. Wypróbuj je już teraz i przekonaj się, jaką wygodę przynosi!
