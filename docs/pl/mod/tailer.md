---
url: /pl/mod/tailer.md
---
# x tailer

Framework kolejki komunikatów dla agentów.



Obsługuje tryb wielu zapisujących i jednego odczytującego dla komunikacji

A2A (agent do agenta).


::: tip Użyj run, aby uruchomić nasłuch, i send, aby wysyłać wiadomości.
Ustaw zmienną środowiskową ___X_CMD_TAILER_HANDLE, aby dostosować obsługę wiadomości.
:::


## Przykłady

Przykład: uruchom nasłuch kolejki komunikatów

```sh
x tailer run /tmp/mq
```

Przykład: wyślij wiadomość do kolejki

```sh
x tailer send /tmp/mq "hello world"
```

Przykład: ustaw próg GC na 20000 komunikatów

```sh
x tailer run --gc 20000 /tmp/mq
```

Przykład: sprawdź liczbę oczekujących wiadomości

```sh
x tailer pending /tmp/mq
```

Przykład: subskrybuj kolejkę mymq w katalogu subskrypcji

```sh
x tailer sub /tmp/subscriptions mymq /tmp/mq
```

Przykład: jednorazowa subskrypcja, automatycznie anulowana po publikacji

```sh
x tailer sub --once /tmp/subscriptions mymq /tmp/mq
```

Przykład: anuluj subskrypcję mymq

```sh
x tailer unsub /tmp/subscriptions mymq
```

Przykład: opublikuj wiadomość do wszystkich subskrybentów

```sh
x tailer pub /tmp/subscriptions
```

Przykład: opublikuj tylko dla subskrybentów jednorazowych

```sh
x tailer pub --once /tmp/subscriptions
```

Przykład: przetestuj przepustowość i opóźnienie na 10000 wiadomości

```sh
x tailer test --count 10000
```

Przykład: uruchom nadawcę w kontenerze Docker

```sh
x tailer test --docker 10000
```

Przykład: testuj obrazem bash:3 i powłoką sh

```sh
x tailer test --docker --docker-image bash:3 --docker-shell sh 20000
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x tailer run](/pl/mod/tailer/run.md) | Uruchom nasłuch kolejki komunikatów, stale odczytuj i przetwarzaj komunikaty |
| [x tailer send](/pl/mod/tailer/send.md) | Wyślij wiadomość do kolejki |
| [x tailer pending](/pl/mod/tailer/pending.md) | Sprawdź liczbę oczekujących wiadomości w kolejce |
| [x tailer stop](/pl/mod/tailer/stop.md) | Zatrzymaj działający nasłuch kolejki komunikatów |
| [x tailer sub](/pl/mod/tailer/sub.md) | Subskrybuj kolejkę komunikatów |
| [x tailer unsub](/pl/mod/tailer/unsub.md) | Anuluj subskrypcję kolejki komunikatów |
| [x tailer pub](/pl/mod/tailer/pub.md) | Opublikuj wiadomość do wszystkich subskrybentów |
| [x tailer test](/pl/mod/tailer/test.md) | Testuj przepustowość i opóźnienie tailera |
| [x tailer sublist](/pl/mod/tailer/sublist.md) | Wypisz wszystkich subskrybentów |
| [x tailer service](/pl/mod/tailer/service.md) | Zarządzaj usługą Gateway |
