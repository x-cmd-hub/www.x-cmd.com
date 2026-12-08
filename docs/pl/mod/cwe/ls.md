---
url: /pl/mod/cwe/ls.md
---
# x cwe ls

Strumieniuje wszystkie zbuforowane wiersze CWE. TTY → selektor fzf; potok → TSV. Automatycznie odświeża się, gdy pamięć podręczna jest nieaktualna (&gt;30 dni).

## Przykłady

Automatycznie: selektor fzf, gdy stdout jest TTY, surowy TSV przy potoku; automatycznie odświeża pamięć podręczną, jeśli ma ponad 30 dni

```sh
x cwe ls
```

Wymuś surowy TSV (dobrze do potokowania do awk/grep/fzf --filter)

```sh
x cwe ls --tsv
```

Strumować każdy wiersz jako czytelne bloki

```sh
x cwe ls --yml
```

Strumować każdy wiersz jako JSON (jeden rekord na wiersz)

```sh
x cwe ls --json
```

Strumować każdy wiersz jako CSV

```sh
x cwe ls --csv
```

Ładna tabela o stałej szerokości (nagłówek + wyrównane kolumny)

```sh
x cwe ls --table
```

Wymuś interaktywny selektor fzf (panel podglądu = pełny rekord)

```sh
x cwe ls fz
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x cwe ls fz](#x-cwe-ls-fz) | Interaktywny selektor fzf (panel podglądu = pełny rekord) |


### x cwe ls fz

Interaktywny selektor fzf (panel podglądu = pełny rekord)


- **Użycie**:

```sh
x cwe ls fz|--fz
```