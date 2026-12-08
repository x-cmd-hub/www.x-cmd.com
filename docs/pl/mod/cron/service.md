---
url: /pl/mod/cron/service.md
---
# x cron service

Zarządzaj demonem cron


::: tip
Demon zatrzymał się niespodziewanie? Sprawdź przez x cron service status i przejrzyj logi przez service log
:::


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x cron service start](#x-cron-service-start) | Uruchom demona cron |
| [x cron service stop](#x-cron-service-stop) | Zatrzymaj demona cron |
| [x cron service restart](#x-cron-service-restart) | Uruchom ponownie demona cron |
| [x cron service status](#x-cron-service-status) | Pokaż status demona cron |
| [x cron service log](#x-cron-service-log) | Pokaż logi demona cron |
| [x cron service run](#x-cron-service-run) | Uruchom demona cron na pierwszym planie (wyjście przekierowane do logu) |


### x cron service start

Uruchom demona cron


- **Użycie**:

```sh
x cron service start
```

### x cron service stop

Zatrzymaj demona cron


- **Użycie**:

```sh
x cron service stop
```

### x cron service restart

Uruchom ponownie demona cron


- **Użycie**:

```sh
x cron service restart
```

### x cron service status

Pokaż status demona cron


- **Użycie**:

```sh
x cron service status
```

### x cron service log

Pokaż logi demona cron


- **Użycie**:

```sh
x cron service log [OPTIONS] [FLAGS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `-n` |  | Wyświetl ostatnie N wierszy logów |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `-f` | Ciągle śleduj wyjście logów |


### x cron service run

Uruchom demona cron na pierwszym planie (wyjście przekierowane do logu)


- **Użycie**:

```sh
x cron service run
```