---
url: /pl/mod/cve/ls.md
---
# x cve ls

Strumuje wszystkie wiersze CVE z pamięci podręcznej. TTY → selektor fzf; potok → TSV. Automatycznie odświeża bieżący i poprzedni rok, jeśli są nieaktualne (&gt;1h).

## Przykłady

Automatycznie: selektor fzf, gdy stdout jest TTY, surowy TSV przy potoku; automatycznie odświeża pliki bieżącego i poprzedniego roku, jeśli mają ponad 1 godzinę

```sh
x cve ls
```

Wymuś surowy TSV (dobrze do potokowania do awk/grep/fzf --filter)

```sh
x cve ls --tsv
```

Strumować każdy wiersz jako czytelne bloki

```sh
x cve ls --yml
```

Strumować każdy wiersz jako JSON (jeden rekord na wiersz)

```sh
x cve ls --json
```

Strumować każdy wiersz jako CSV

```sh
x cve ls --csv
```

Ładna tabela o stałej szerokości (nagłówek + wyrównane kolumny)

```sh
x cve ls --table
```

Wymuś interaktywny selektor fzf (z panelem podglądu --yml)

```sh
x cve ls fz
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x cve ls fz](#x-cve-ls-fz) | Interaktywny selektor fzf (panel podglądu = x cve info --yml &lt;id&gt;) |


### x cve ls fz

Interaktywny selektor fzf (panel podglądu = x cve info --yml &lt;id&gt;)


- **Użycie**:

```sh
x cve ls fz|--fz
```