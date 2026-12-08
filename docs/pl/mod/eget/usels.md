---
url: /pl/mod/eget/usels.md
---
# x eget usels

Wypisz wszystkie wpisy zainstalowane przez use (owner/repo i nazwa binarki), TSV z nagłówkiem

## Przykłady

Wypisz wszystkie wpisy instalacji

```sh
x eget usels
```

Policz instalacje (pomiń nagłówek)

```sh
x eget usels | tail -n +2 | wc -l
```

Filtruj według konkretnego repozytorium

```sh
x eget usels | grep ripgrep
```

## Użycie

```sh
x eget usels
```