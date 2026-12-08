---
url: /pl/mod/install/--run.md
---
# x install --run

Uruchom polecenie instalacji, aby zainstalować oprogramowanie (domyślnie wybór interaktywny)

## Przykłady

Interaktywnie wybierz i uruchom polecenie instalacji Git

```sh
x install git
```

Automatycznie zainstaluj jq za pomocą brew

```sh
x install --auto brew/jq
```

Automatycznie wybierz najlepszą metodę instalacji bun

```sh
x install --auto best/bun
```

## Użycie

```sh
x install --run [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa oprogramowania lub format z prefiksem, np. brew/jq, sys/git, best/bun |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--auto` | Automatycznie kieruj według prefiksu (brew/*, apt/*, npm/*, sys/*, best/* itd.) |
