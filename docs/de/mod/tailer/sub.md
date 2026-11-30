---
url: /de/mod/tailer/sub.md
---
# x tailer sub

Eine Nachrichtenwarteschlange abonnieren

## Beispiele

Beispiel: mymq-Warteschlange abonnieren

```sh
x tailer sub /tmp/subscriptions mymq /tmp/mq
```

Beispiel: mymq-Warteschlange einmalig abonnieren

```sh
x tailer sub --once /tmp/subscriptions mymq /tmp/mq
```

## Verwendung

```sh
x tailer sub [FLAGS] <#1> <#2> <#3>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad zum Abonnementverzeichnis |
| `#2` | Name des Abonnenten |
| `#3` | Pfad zum Nachrichten-Queue-Ordner |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--once` | Einmaliges Abonnement, nach dem Veröffentlichen automatisch gekündigt |
