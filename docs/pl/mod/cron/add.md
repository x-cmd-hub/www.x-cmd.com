---
url: /pl/mod/cron/add.md
---
# x cron add

Dodaj zadanie cron


::: tip
Nie masz pewności, czy wyrażenie cron jest poprawne? Najpierw przetestuj je przez x cron match
:::


## Użycie

```sh
x cron add [OPTIONS] [FLAGS] <#1> <#2>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Wyrażenie czasu cron (min godzina dzień miesiąc dzień tygodnia) |
| `#2` | Polecenie do wykonania |


## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--ns` |  | Określ przestrzeń nazw (domyślnie DEFAULT) |
| `--name` |  | Określ nazwę zadania (musi być unikalna) |
| `--desc` |  | Opis zadania |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--once` | Uruchom tylko raz, usuń automatycznie po wykonaniu |
