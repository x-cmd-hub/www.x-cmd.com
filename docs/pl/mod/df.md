---
url: /pl/mod/df.md
---
# x df

Rozbudowane polecenie `df` łączące wyjście `df` i `mount`.

Obsługuje wiele formatów wyjścia: aplikację TUI, CSV, TSV oraz surowy.



Kolumny specyficzne dla platformy:
- Linux/Windows: System plików, Typ, Rozmiar, Zajęte, Wolne, Wykorzystanie %, Mounted_path, Mounted_attr
- macOS: System plików, Typ, Rozmiar, Zajęte, Wolne, Pojemność, iused, ifree, %iused, Mounted_path, Mounted_attr


::: tip Zachowanie domyślne (--auto):
- TTY: interaktywny TUI
- Przekierowanie: format TSV
:::


## Przykłady

Widok interaktywny (TTY) lub wyjście TSV (przekierowanie)

```sh
x df
```

Wyświetl wykorzystanie dysku w aplikacji TUI

```sh
x df --app
```

Wyświetl informacje o dysku w formacie CSV

```sh
x df --csv
```

Wyświetl informacje o dysku w formacie TSV

```sh
x df --tsv
```

Pokaż rozmiary w postaci czysto liczbowej (bez konwersji jednostek)

```sh
x df --numeric
```

## Użycie

```sh
x df
```