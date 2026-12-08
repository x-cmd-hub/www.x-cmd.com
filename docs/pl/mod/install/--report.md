---
url: /pl/mod/install/--report.md
---
# x install --report

Wyświetl najnowszą migawkę karty projektu (popularność, ostatnia aktywność, scorecard) dla oprogramowania


::: tip Pobiera latest.card.yml z x-cmd-install-stat, z pamięcią podręczną na 1 dzień, aby podgląd fzf nigdy nie pobierał go ponownie.
To jest również to, co panel wyboru fzf pokazuje po prawej stronie.
:::


## Przykłady

Wyświetl najnowszą kartę projektu jq

```sh
x install --report jq
```

Wyprowadź surowy YAML karty jq

```sh
x install --report --yml jq
```

## Użycie

```sh
x install --report [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa oprogramowania do wyszukania |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--yml` | Wyprowadź surowy YAML karty zamiast wyrenderowanej karty |
