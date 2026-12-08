---
url: /pl/mod/cron/history.md
---
# x cron history

Wyświetl szczegóły wykonania zadania cron (pokazuje ostatnie, jeśli znacznik czasu jest pominięty)

## Użycie

```sh
x cron history [OPTIONS] <#1> <#2>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa zadania |
| `#2` | Znacznik czasu wykonania (unix epoch), pomiń, aby pokazać ostatni |


## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--ns` |  | Określ przestrzeń nazw (domyślnie DEFAULT) |
