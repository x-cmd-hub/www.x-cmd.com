---
url: /de/mod/tailer.md
---
# x tailer

Nachrichten-Queue-Framework für Agenten.



Unterstützt den Modus mehrerer Schreiber und eines Lesers für die

A2A-Kommunikation (Agent zu Agent).


::: tip Mit run den Listener starten, mit send Nachrichten senden.
Setze die Umgebungsvariable ___X_CMD_TAILER_HANDLE, um den Nachrichtenhandler anzupassen.
:::


## Beispiele

Beispiel: Nachrichten-Queue-Listener starten

```sh
x tailer run /tmp/mq
```

Beispiel: Nachricht an die Warteschlange senden

```sh
x tailer send /tmp/mq "hello world"
```

Beispiel: GC-Schwellenwert auf 20000 Nachrichten setzen

```sh
x tailer run --gc 20000 /tmp/mq
```

Beispiel: Anzahl der ausstehenden Nachrichten abfragen

```sh
x tailer pending /tmp/mq
```

Beispiel: mymq-Warteschlange im Abonnementverzeichnis abonnieren

```sh
x tailer sub /tmp/subscriptions mymq /tmp/mq
```

Beispiel: Einmaliges Abonnement, nach dem Veröffentlichen automatisch beendet

```sh
x tailer sub --once /tmp/subscriptions mymq /tmp/mq
```

Beispiel: mymq abbestellen

```sh
x tailer unsub /tmp/subscriptions mymq
```

Beispiel: Nachricht an alle Abonnenten veröffentlichen

```sh
x tailer pub /tmp/subscriptions
```

Beispiel: An Einmal-Abonnenten veröffentlichen

```sh
x tailer pub --once /tmp/subscriptions
```

Beispiel: Durchsatz und Latenz mit 10000 Nachrichten testen

```sh
x tailer test --count 10000
```

Beispiel: Sender in einem Docker-Container testen

```sh
x tailer test --docker 10000
```

Beispiel: Mit Image bash:3 und Shell sh testen

```sh
x tailer test --docker --docker-image bash:3 --docker-shell sh 20000
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x tailer run](/de/mod/tailer/run.md) | Nachrichten-Queue-Listener starten, Nachrichten kontinuierlich lesen und verarbeiten |
| [x tailer send](/de/mod/tailer/send.md) | Nachricht an die Warteschlange senden |
| [x tailer pending](/de/mod/tailer/pending.md) | Anzahl der ausstehenden Nachrichten in der Warteschlange abfragen |
| [x tailer stop](/de/mod/tailer/stop.md) | Einen laufenden Nachrichten-Queue-Listener beenden |
| [x tailer sub](/de/mod/tailer/sub.md) | Eine Nachrichtenwarteschlange abonnieren |
| [x tailer unsub](/de/mod/tailer/unsub.md) | Eine Nachrichtenwarteschlange abbestellen |
| [x tailer pub](/de/mod/tailer/pub.md) | Nachricht an alle Abonnenten veröffentlichen |
| [x tailer test](/de/mod/tailer/test.md) | Durchsatz- und Latenzleistung von tailer testen |
| [x tailer sublist](/de/mod/tailer/sublist.md) | Alle Abonnenten auflisten |
| [x tailer service](/de/mod/tailer/service.md) | Gateway-Dienst verwalten |
