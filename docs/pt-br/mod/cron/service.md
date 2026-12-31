---
url: /pt-br/mod/cron/service.md
---
# x cron service

Gerenciar o daemon cron


::: tip
O daemon parou inesperadamente? Verifique com x cron service status e inspecione os logs com service log
:::


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x cron service start](#x-cron-service-start) | Iniciar o daemon cron |
| [x cron service stop](#x-cron-service-stop) | Parar o daemon cron |
| [x cron service restart](#x-cron-service-restart) | Reiniciar o daemon cron |
| [x cron service status](#x-cron-service-status) | Mostrar o status do daemon cron |
| [x cron service log](#x-cron-service-log) | Mostrar os logs do daemon cron |
| [x cron service run](#x-cron-service-run) | Executar o daemon cron em primeiro plano (saída redirecionada para o log) |


### x cron service start

Iniciar o daemon cron


- **Uso**:

```sh
x cron service start
```

### x cron service stop

Parar o daemon cron


- **Uso**:

```sh
x cron service stop
```

### x cron service restart

Reiniciar o daemon cron


- **Uso**:

```sh
x cron service restart
```

### x cron service status

Mostrar o status do daemon cron


- **Uso**:

```sh
x cron service status
```

### x cron service log

Mostrar os logs do daemon cron


- **Uso**:

```sh
x cron service log [OPTIONS] [FLAGS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `-n` |  | Saída as últimas N linhas dos logs |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `-f` | Acompanhar a saída dos logs continuamente |


### x cron service run

Executar o daemon cron em primeiro plano (saída redirecionada para o log)


- **Uso**:

```sh
x cron service run
```