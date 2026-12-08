---
url: /pl/mod/abox/pause.md
---
# x abox pause

Wstrzymaj wskazany kontener abox


::: tip Wstrzymanie konteneru zamraża jego procesy bez zatrzymywania go.
Jeśli nie podano nazwy kontenera, domyślnie wstrzymywany jest kontener o nazwie "abox-0".
:::


## Przykłady

Wstrzymaj domyślny kontener

```sh
x abox pause
```

Wstrzymaj kontener o nazwie mybox

```sh
x abox pause mybox
```

## Użycie

```sh
x abox pause <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa kontenera (opcjonalnie, domyślnie abox-0) |
