---
url: /pl/mod/abox/cmdi.md
---
# x abox cmdi

Wykonaj polecenie w kontenerze (interaktywnie)


::: tip Wykonuje polecenie we wskazanym kontenerze w trybie interaktywnym z przydzielonym TTY.
Jeśli nie podano polecenia, domyślnie używany jest bash.

Jeśli nie podano nazwy kontenera, domyślnie używany jest kontener o nazwie "abox-0".
:::


## Przykłady

Uruchom interaktywny bash w kontenerze mybox

```sh
x abox cmdi -n mybox bash
```

Uruchom interaktywny bash jako root w domyślnym kontenerze

```sh
x abox cmdi -r bash
```

## Użycie

```sh
x abox cmdi [OPTIONS] [FLAGS] <#1>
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
