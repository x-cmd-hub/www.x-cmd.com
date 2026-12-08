---
url: /pl/mod/abox/login.md
---
# x abox login

Zaloguj się do kontenera (uruchom bash)


::: tip Uruchamia w kontenerze powłokę bash do bezpośredniej obsługi.
Jeśli nie podano nazwy kontenera, domyślnie loguje się do kontenera o nazwie "abox-0".
:::


## Przykłady

Zaloguj się do domyślnego kontenera

```sh
x abox login
```

Zaloguj się do kontenera o nazwie mybox

```sh
x abox login mybox
```

## Użycie

```sh
x abox login <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa kontenera (opcjonalnie, domyślnie abox-0) |
