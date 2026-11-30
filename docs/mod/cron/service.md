---
url: /mod/cron/service.md
---
# x cron service

Manage the cron daemon


::: tip
Daemon stopped unexpectedly? Check with x cron service status, inspect logs with service log
:::


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cron service start](#x-cron-service-start) | Start the cron daemon |
| [x cron service stop](#x-cron-service-stop) | Stop the cron daemon |
| [x cron service restart](#x-cron-service-restart) | Restart the cron daemon |
| [x cron service status](#x-cron-service-status) | Show the cron daemon status |
| [x cron service log](#x-cron-service-log) | Show the cron daemon logs |
| [x cron service run](#x-cron-service-run) | Run the cron daemon in the foreground (output redirected to log) |


### x cron service start

Start the cron daemon


- **Usage**:

```sh
x cron service start
```

### x cron service stop

Stop the cron daemon


- **Usage**:

```sh
x cron service stop
```

### x cron service restart

Restart the cron daemon


- **Usage**:

```sh
x cron service restart
```

### x cron service status

Show the cron daemon status


- **Usage**:

```sh
x cron service status
```

### x cron service log

Show the cron daemon logs


- **Usage**:

```sh
x cron service log [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-n` |  | Output the last N lines of logs |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-f` | Follow log output continuously |


### x cron service run

Run the cron daemon in the foreground (output redirected to log)


- **Usage**:

```sh
x cron service run
```