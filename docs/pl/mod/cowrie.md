---
url: /pl/mod/cowrie.md
---
# x cowrie

Moduł cowrie, zbudowany na Dockerze, zapewnia prosty sposób uruchamiania i zarządzania cowrie, dzięki czemu użytkownicy mogą łatwo konfigurować i testować własne środowiska honeypot.

Cowrie (https://github.com/cowrie/cowrie) to open-source'owy interaktywny projekt honeypot. Symuluje rzeczywiste środowisko usług SSH i Telnet, pozwalając atakującym swobodnie poruszać się w honeypocie, jednocześnie rejestrując wszystkie ich działania do późniejszej analizy ich wzorców ataków i zbierania złośliwego oprogramowania.

## Przykłady

Utwórz i uruchom kontener cowrie przy użyciu domyślnej konfiguracji

```sh
x cowrie run
```

Utwórz i uruchom kontener Cowrie o nazwie 'test'

```sh
x cowrie run --name test
```

Połącz się przez ssh z kontenerem cowrie działającym na porcie 2223

```sh
x cowrie test
```

Pokaż uruchomione logi kontenera cowrie

```sh
x cowrie log
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x cowrie run](/pl/mod/cowrie/run.md) | Utwórz i uruchom kontener cowrie |
| [x cowrie test](/pl/mod/cowrie/test.md) | Połącz się przez ssh z uruchomionym kontenerem Cowrie |
| [x cowrie log](/pl/mod/cowrie/log.md) | Pokaż logi kontenera cowrie |
| [x cowrie status](/pl/mod/cowrie/status.md) | Pokaż status kontenera cowrie |
| [x cowrie stop](/pl/mod/cowrie/stop.md) | Zatrzymaj kontener cowrie |
| [x cowrie restart](/pl/mod/cowrie/restart.md) | Uruchom ponownie kontener cowrie |
