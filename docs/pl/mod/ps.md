---
url: /pl/mod/ps.md
---
# x ps

Przeglądarka stanu procesów PS do wyświetlania informacji o uruchomionych procesach.

Obsługuje interaktywne przeglądanie, wiele formatów wyjścia (CSV, JSON, TSV) i inne.

## Przykłady

Przykład: wyświetlanie procesów w interaktywnej aplikacji csv

```sh
x ps
```

Przykład: interaktywne wyświetlanie procesów za pomocą fzf

```sh
x ps fz
```

Przykład: pobranie czasu uruchomienia bieżącego procesu

```sh
x ps stime
```

Przykład: pobranie czasu uruchomienia PID 1234

```sh
x ps stime 1234
```

Przykład: wyjście w formacie CSV

```sh
x ps --csv
```

Przykład: konwersja danych ps do formatu JSON

```sh
ps -ef | x ps --tojson
```

Przykład: wyjście informacji o procesach w formacie JSON

```sh
x ps --json
```

Przykład: konwersja wyjścia ps aux do CSV

```sh
ps aux | x ps --tocsv
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x ps fz](/pl/mod/ps/fz.md) | Interaktywne wyświetlanie procesów za pomocą fzf |
| [x ps stime](/pl/mod/ps/stime.md) | Pobranie czasu uruchomienia procesu jako znacznika czasu |
| [x ps tree](/pl/mod/ps/tree.md) | Wyświetlanie drzewa procesów przy użyciu przechodzenia BFS.

Obsługuje wiele formatów wyjścia i może być automatycznie wykrywany na podstawie stdout. |
| [x ps monitor](/pl/mod/ps/monitor.md) | Odpytuje co sekundę wykorzystanie CPU/pamięci pojedynczego PID, a na koncu wypisuje podsumowanie YAML z min/max/avg dla cpu, rss_kb, threads oraz (w Linuksie) children. Domyślna liczba próbek to 5; -c 0 oznacza działanie do przerwania Ctrl-C lub zakończenia procesu. |
| [x ps --tocsv](/pl/mod/ps/--tocsv.md) | Konwersja danych ps do formatu CSV |
| [x ps --tojson](/pl/mod/ps/--tojson.md) | Konwersja danych ps do formatu JSON |
