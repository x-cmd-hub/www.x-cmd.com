---
url: /pl/mod/abox/restart.md
---
# x abox restart

Uruchom ponownie wskazany kontener abox


::: tip
Jeśli nie podano nazwy kontenera, domyślnie restartowany jest kontener o nazwie "abox-0".
:::


## Przykłady

Uruchom ponownie domyślny kontener abox-0

```sh
x abox restart
```

Uruchom ponownie kontener o nazwie mybox

```sh
x abox restart mybox
```

## Użycie

```sh
x abox restart <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa kontenera (opcjonalnie, domyślnie abox-0) |
