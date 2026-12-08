---
url: /pl/mod/worker/run.md
---
# x worker run

Uruchom proces worker w tle


::: tip
Długo działający skrypt zajmuje terminal? Nadaj mu nazwę przez --name i uruchom w tle; logi są automatycznie zapisywane w runner.$name
:::


## Użycie

```sh
x worker run [OPTIONS] [FLAGS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--ns` |  | Określ przestrzeń nazw |
| `--name` |  | Określ nazwę workera |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--` | Separator między opcjami a wykonywanym poleceniem |
