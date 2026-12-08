---
url: /pl/mod/stat/cookbook-1.md
---

# x stat - ulepszony podgląd informacji o plikach

Polecenie `x stat` to rozbudowana wersja standardowego polecenia `stat`, oferująca bogatszą funkcjonalność: kilka formatów wyjścia (JSON, CSV, TSV) oraz interaktywny interfejs użytkownika (TUI). Pomaga wygodniej i szybciej oglądać informacje o plikach.

## Szybki start

### Podgląd informacji o wszystkich plikach w bieżącym katalogu

Użyj polecenia `x stat`, aby zobaczyć szczegółowe informacje o wszystkich plikach w bieżącym katalogu, domyślnie wyświetlane w TUI (Text User Interface):

```bash
x stat
```

**demo**

### Podgląd informacji o wskazanym pliku

Aby zobaczyć informacje o konkretnych plikach, po prostu podaj nazwę pliku jako argument:

```bash
x stat testfile.txt
```

To wyświetli szczegółowe informacje o pliku `testfile.txt`.

### Różne formaty wyjścia

`x stat` obsługuje kilka formatów wyjścia, dzięki czemu łatwo zaimportować dane do innych narzędzi lub programów:

::::ul
:::li Format JSON
Użyj opcji `-j` lub `--json` dla wyjścia w formacie JSON
```bash
x stat -j
```
:::

:::li Format CSV
Użyj opcji `-c` lub `--csv` dla wyjścia w formacie CSV
```bash
x stat -c
```
:::

:::li Format TSV
Użyj opcji `-t` lub `--tsv` dla wyjścia w formacie TSV
```bash
x stat -t
```
:::
::::

### Interaktywny interfejs użytkownika (TUI)

`x stat` domyślnie używa TUI do wyświetlania informacji o plikach, zapewniając bardziej intuicyjne doświadczenie. Do przeglądania informacji o plikach możesz używać strzałek i spacji. Jeśli chcesz wymusić TUI, użyj opcji `--app`:

```bash
x stat --app
```

::: tip
x stat obsługuje kilka formatów wyjścia, aby zaspokoić potrzeby różnych scenariuszy
:::

## Więcej informacji

Odwiedź naszą stronę główną, aby dowiedzieć się więcej: [https://x-cmd.com/mod/stat](https://x-cmd.com/mod/stat)
