---
url: /de/mod/cron/service.md
---
# x cron service

Cron-Daemon verwalten


::: tip
Daemon unerwartet gestoppt? Mit x cron service status prüfen, Logs mit service log einsehen
:::


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x cron service start](#x-cron-service-start) | Cron-Daemon starten |
| [x cron service stop](#x-cron-service-stop) | Cron-Daemon stoppen |
| [x cron service restart](#x-cron-service-restart) | Cron-Daemon neu starten |
| [x cron service status](#x-cron-service-status) | Status des Cron-Daemons anzeigen |
| [x cron service log](#x-cron-service-log) | Protokolle des Cron-Daemons anzeigen |
| [x cron service run](#x-cron-service-run) | Cron-Daemon im Vordergrund ausführen (Ausgabe in das Protokoll umgeleitet) |


### x cron service start

Cron-Daemon starten


- **Verwendung**:

```sh
x cron service start
```

### x cron service stop

Cron-Daemon stoppen


- **Verwendung**:

```sh
x cron service stop
```

### x cron service restart

Cron-Daemon neu starten


- **Verwendung**:

```sh
x cron service restart
```

### x cron service status

Status des Cron-Daemons anzeigen


- **Verwendung**:

```sh
x cron service status
```

### x cron service log

Protokolle des Cron-Daemons anzeigen


- **Verwendung**:

```sh
x cron service log [OPTIONS] [FLAGS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `-n` |  | Die letzten N Protokollzeilen ausgeben |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-f` | Protokollausgabe laufend verfolgen |


### x cron service run

Cron-Daemon im Vordergrund ausführen (Ausgabe in das Protokoll umgeleitet)


- **Verwendung**:

```sh
x cron service run
```