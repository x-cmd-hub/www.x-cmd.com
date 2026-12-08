---
url: /pl/mod/mosh.md
---
# x mosh

Mosh (https://mosh.org/) to interaktywna alternatywa dla SSH, która obsługuje roaming, połączenia przerywane, inteligentne lokalne echo oraz edycję wierszy.

Ten moduł preferuje lokalne polecenie mosh. Jeśli nie jest dostępne, zostanie pobrane i uruchomione przez pixi, bez instalacji i bez wpływu na środowisko lub zależności systemowe (Windows nie jest jeszcze obsługiwany).

Więcej informacji o pixi znajdziesz na https://prefix.dev/ lub uruchom `pixi --help`.

## Przykłady

Połącz się ze zdalnym serwerem

```sh
x mosh root@192.168.1.134
```

Wybierz port UDP 80 dla Mosh

```sh
x mosh -p 80 root@192.168.1.134
```

Połącz się ze zdalnym serwerem przez port 2222

```sh
x mosh --ssh="ssh -p 2222" root@192.168.1.134
```

Równoważne poleceniu 'mosh -h'

```sh
x mosh -- -h
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mosh --](/pl/mod/mosh/--.md) | Uruchom bezpośrednio polecenie 'mosh' |
