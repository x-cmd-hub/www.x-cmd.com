---
url: /pl/mod/endlessh.md
---
# x endlessh

Moduł endlessh jest modułem opakowującym opartym na Dockerze, który zapewnia szybkie uruchamianie i zarządzanie endlessh-go.

endlessh-go (https://github.com/shizunge/endlessh-go) to narzędzie typu honeypot zaimplementowane w Go. Dziedziczy potężne możliwości endlessh, takie jak opóźnianie odpowiedzi, które wprowadza złośliwe skanery lub zautomatyzowane skrypty atakujących w stan wstrzymania, przez co zużywa czas i zasoby atakującego.

W przeciwieństwie do endlessh potrafi eksportować metryki Prometheus i pulpity Grafana, zapewniając użytkownikom bardziej intuicyjną wizualizację źródeł ataków (użytkownicy potrzebujący pulpitu wizualnego znajdą szczegółowe instrukcje w repozytorium Github endlessh-go).

## Przykłady

Utwórz i uruchom kontener endlessh z domyślną konfiguracją

```sh
x endlessh run
```

Utwórz i uruchom kontener endlessh o nazwie 'test'

```sh
x endlessh run --name test
```

Połączyć się przez ssh z kontenerem endlessh działającym na porcie 2222

```sh
x endlessh test
```

Pokaż uruchomione logi kontenera endlessh

```sh
x endlessh log
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x endlessh run](/pl/mod/endlessh/run.md) | Utwórz i uruchom kontener endlessh |
| [x endlessh test](/pl/mod/endlessh/test.md) | Połączenie z działającym kontenerem endlessh przez ssh |
| [x endlessh log](/pl/mod/endlessh/log.md) | Pokaż uruchomione logi kontenera endlessh |
| [x endlessh status](/pl/mod/endlessh/status.md) | Pokaż stan kontenera endlessh |
| [x endlessh stop](/pl/mod/endlessh/stop.md) | Zatrzymaj kontener endlessh |
| [x endlessh restart](/pl/mod/endlessh/restart.md) | Uruchom ponownie kontener endlessh |
