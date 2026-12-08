---
url: /pl/mod/eget/ls.md
---
# x eget ls

Bez argumentów wypisuje wszystkie pakiety instalowalne przez eget z bazy x install; z repozytorium wypisuje jego wydania lub artefakty konkretnego wydania


::: tip Wywołanie `x eget ls` bez argumentów filtruje TSV z x install, pozostawiając wiersze, których kolumna rule zawiera `/eget`, i wypisuje TSV z 3 kolumnami: NAME / REPO / DESCRIPTION.
Lista jest duża (~800 pozycji) i przyjazna rurociągom: `x eget ls | grep ripgrep`, `x eget ls | head`, `x eget ls | fzf`.
:::


## Przykłady

Wypisz wszystkie pakiety instalowalne przez eget (z x install)

```sh
x eget ls
```

Filtruj według słowa kluczowego

```sh
x eget ls | grep ripgrep
```

Wypisz wszystkie wydania repozytorium

```sh
x eget ls BurntSushi/ripgrep
```

Wypisz artefakty w konkretnym wydaniu

```sh
x eget ls BurntSushi/ripgrep 14.1.0
```

Wypisz wydania GitLab

```sh
x eget ls gl:owner/repo
```

## Użycie

```sh
x eget ls [FLAGS] <#1> <#2>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Repozytorium (user/repo lub krótka nazwa gh:/gl:/cb:) |
| `#2` | Tag wydania (pomiń, aby wypisać wszystkie wydania) |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--forge` | Wskaż forge |
| `--limit` | Maksymalna liczba wydania do wypisania (domyślnie 20) |
| `--no-ccmd` | Pomiń cache i wymuś świeże zapytanie do API |
