---
url: /pl/mod/tailer/sub.md
---
# x tailer sub

Subskrybuj kolejkę komunikatów

## Przykłady

Przykład: subskrybuj kolejkę mymq

```sh
x tailer sub /tmp/subscriptions mymq /tmp/mq
```

Przykład: jednorazowa subskrypcja kolejki mymq

```sh
x tailer sub --once /tmp/subscriptions mymq /tmp/mq
```

## Użycie

```sh
x tailer sub [FLAGS] <#1> <#2> <#3>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka do katalogu subskrypcji |
| `#2` | Nazwa subskrybenta |
| `#3` | Ścieżka do folderu kolejki komunikatów |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--once` | Jednorazowa subskrypcja, automatycznie anulowana po publikacji |
