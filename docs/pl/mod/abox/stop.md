---
url: /pl/mod/abox/stop.md
---
# x abox stop

Zatrzymaj wskazany kontener abox


::: tip
Jeśli nie podano nazwy kontenera, domyślnie zatrzymywany jest kontener o nazwie "abox-0".
:::


## Przykłady

Zatrzymaj domyślny kontener abox-0

```sh
x abox stop
```

Zatrzymaj kontener o nazwie mybox

```sh
x abox stop mybox
```

## Użycie

```sh
x abox stop <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa kontenera (opcjonalnie, domyślnie abox-0) |
