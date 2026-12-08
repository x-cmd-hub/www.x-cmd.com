---
url: /pl/mod/abox/rm.md
---
# x abox rm

Usuń wskazany kontener abox


::: tip Wymusza usunięcie kontenera, nawet jeśli jest uruchomiony.
Jeśli nie podano nazwy kontenera, domyślnie usuwany jest kontener o nazwie "abox-0".
:::


## Przykłady

Usuń domyślny kontener abox-0

```sh
x abox rm
```

Usuń kontener o nazwie mybox

```sh
x abox rm mybox
```

## Użycie

```sh
x abox rm [OPTIONS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa kontenera |


## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `-n`, `--name` |  | Nazwa kontenera |
