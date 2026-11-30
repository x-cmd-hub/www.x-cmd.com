---
url: /es/mod/cron/service.md
---
# x cron service

Gestionar el demonio cron


::: tip
¿El demonio se detuvo inesperadamente? Compruébelo con x cron service status y revise los registros con service log
:::


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x cron service start](#x-cron-service-start) | Iniciar el demonio cron |
| [x cron service stop](#x-cron-service-stop) | Detener el demonio cron |
| [x cron service restart](#x-cron-service-restart) | Reiniciar el demonio cron |
| [x cron service status](#x-cron-service-status) | Mostrar el estado del demonio cron |
| [x cron service log](#x-cron-service-log) | Mostrar los registros del demonio cron |
| [x cron service run](#x-cron-service-run) | Ejecutar el demonio cron en primer plano (salida redirigida al registro) |


### x cron service start

Iniciar el demonio cron


- **Uso**:

```sh
x cron service start
```

### x cron service stop

Detener el demonio cron


- **Uso**:

```sh
x cron service stop
```

### x cron service restart

Reiniciar el demonio cron


- **Uso**:

```sh
x cron service restart
```

### x cron service status

Mostrar el estado del demonio cron


- **Uso**:

```sh
x cron service status
```

### x cron service log

Mostrar los registros del demonio cron


- **Uso**:

```sh
x cron service log [OPTIONS] [FLAGS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `-n` |  | Salida las últimas N líneas de los registros |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-f` | Seguir la salida de los registros continuamente |


### x cron service run

Ejecutar el demonio cron en primer plano (salida redirigida al registro)


- **Uso**:

```sh
x cron service run
```