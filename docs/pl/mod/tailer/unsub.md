---
url: /pl/mod/tailer/unsub.md
---
# x tailer unsub

Anuluj subskrypcję kolejki komunikatów

## Przykłady

Przykład: anuluj subskrypcję mymq

```sh
x tailer unsub /tmp/subscriptions mymq
```

Przykład: anuluj jednorazową subskrypcję mymq

```sh
x tailer unsub --once /tmp/subscriptions mymq
```

## Użycie

```sh
x tailer unsub [FLAGS] <#1> <#2>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka do katalogu subskrypcji |
| `#2` | Nazwa subskrybenta |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--once` | Anuluj jednorazową subskrypcję |
