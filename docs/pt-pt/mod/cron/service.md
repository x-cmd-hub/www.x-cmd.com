---
url: /pt-pt/mod/cron/service.md
---
# x cron service

Gerir o daemon cron


::: tip
O daemon parou inesperadamente? Verifica com x cron service status e inspeciona os logs com service log
:::


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cron service start](#x-cron-service-start) | Iniciar o daemon cron |
| [x cron service stop](#x-cron-service-stop) | Parar o daemon cron |
| [x cron service restart](#x-cron-service-restart) | Reiniciar o daemon cron |
| [x cron service status](#x-cron-service-status) | Mostrar o estado do daemon cron |
| [x cron service log](#x-cron-service-log) | Mostrar os logs do daemon cron |
| [x cron service run](#x-cron-service-run) | Executar o daemon cron em primeiro plano (saída redirecionada para o log) |


### x cron service start

Iniciar o daemon cron


- **Utilização**:

```sh
x cron service start
```

### x cron service stop

Parar o daemon cron


- **Utilização**:

```sh
x cron service stop
```

### x cron service restart

Reiniciar o daemon cron


- **Utilização**:

```sh
x cron service restart
```

### x cron service status

Mostrar o estado do daemon cron


- **Utilização**:

```sh
x cron service status
```

### x cron service log

Mostrar os logs do daemon cron


- **Utilização**:

```sh
x cron service log [OPTIONS] [FLAGS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `-n` |  | Mostrar as últimas N linhas dos logs |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-f` | Acompanhar continuamente a saída dos logs |


### x cron service run

Executar o daemon cron em primeiro plano (saída redirecionada para o log)


- **Utilização**:

```sh
x cron service run
```