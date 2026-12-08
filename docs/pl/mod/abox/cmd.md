---
url: /pl/mod/abox/cmd.md
---
# x abox cmd

Wykonaj polecenie w kontenerze (nieinteraktywnie)


::: tip Wykonuje polecenie we wskazanym kontenerze bez przydzielania TTY.
Jeśli nie podano polecenia, domyślnie używany jest bash.

Jeśli nie podano nazwy kontenera, domyślnie używany jest kontener o nazwie "abox-0".
:::


## Przykłady

Wykonaj ls -la w kontenerze mybox

```sh
x abox cmd -n mybox ls -la
```

Wykonaj apt update jako root w domyślnym kontenerze

```sh
x abox cmd -r apt update
```

## Użycie

```sh
x abox cmd [OPTIONS] [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Polecenie do wykonania |


## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `-n`, `--name` |  | Nazwa kontenera |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `-r`, `--root` | Wykonaj polecenie jako użytkownik root |
