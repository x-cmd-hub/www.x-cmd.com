---
url: /pl/mod/abox/tmux.md
---
# x abox tmux

Połącz się z kontenerem przez tmux


::: tip Uruchamia sesję tmux w kontenerze, odpowiednią do długotrwałych zadań interaktywnych.
Jeśli nie podano nazwy kontenera, domyślnie łączy się z kontenerem o nazwie "abox-0".
:::


## Przykłady

Połącz się z domyślnym kontenerem przez tmux

```sh
x abox tmux
```

Połącz się z kontenerem o nazwie mybox przez tmux (forma skrócona)

```sh
x abox t mybox
```

Połącz się z kontenerem o nazwie mybox przez tmux i uruchom sesję tmux o nazwie claude

```sh
x abox t mybox:claude
```

## Użycie

```sh
x abox tmux|t <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa kontenera (opcjonalnie, domyślnie abox-0) |
