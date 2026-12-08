---
url: /pl/mod/tailer/pub.md
---
# x tailer pub

Opublikuj wiadomość do wszystkich subskrybentów

## Przykłady

Przykład: opublikuj wiadomość do wszystkich subskrybentów

```sh
x tailer pub /tmp/subscriptions "hello world"
```

Przykład: opublikuj tylko dla subskrybentów jednorazowych

```sh
x tailer pub --once /tmp/subscriptions "hello world"
```

## Użycie

```sh
x tailer pub [FLAGS] <#1> <#2>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka do katalogu subskrypcji |
| `#2` | Wiadomość do opublikowania (nie może zawierać znaków nowej linii) |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--once` | Opublikuj tylko dla subskrybentów jednorazowych |
