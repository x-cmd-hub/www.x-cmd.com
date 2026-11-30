---
url: /es/mod/weixin/bot.md
---
# x weixin bot

Funcionalidad del bot de WeChat

## Ejemplos

Enviar mensaje de texto al bot de WeChat

```sh
x weixin bot send --text "Hello from WeChat bot"
```

Enviar imagen al bot de WeChat

```sh
x weixin bot send --image /path/to/image.jpg
```

Enviar archivo al bot de WeChat

```sh
x weixin bot send --file /path/to/file.pdf
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x weixin bot send](#x-weixin-bot-send) | Enviar mensajes al bot de WeChat |
| [x weixin bot service](#x-weixin-bot-service) | Gestionar el servicio Gateway |
| [x weixin bot data](#x-weixin-bot-data) | Obtener los registros de chat del bot de WeChat |


### x weixin bot send

Enviar mensajes al bot de WeChat


- **Ejemplos**:

Enviar mensaje de texto al bot de WeChat

```sh
x weixin send --text "Hello from WeChat bot"
```

Enviar imagen al bot de WeChat

```sh
x weixin send --image /path/to/image.jpg
```

Enviar archivo al bot de WeChat

```sh
x weixin send --file /path/to/file.pdf
```

- **Uso**:

```sh
x weixin bot send
```

### x weixin bot service

Gestionar el servicio Gateway


- **Ejemplos**:

Ejemplo: comenzar a escuchar mensajes

```sh
x weixin service start
```

Ejemplo: detener el servicio Gateway

```sh
x weixin service stop
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x weixin bot service start](#x-weixin-bot-service-start) | Iniciar el servicio Gateway |
| [x weixin bot service stop](#x-weixin-bot-service-stop) | Detener el servicio Gateway |
| [x weixin bot service restart](#x-weixin-bot-service-restart) | Reiniciar el servicio Gateway |
| [x weixin bot service status](#x-weixin-bot-service-status) | Mostrar el estado del servicio Gateway y sondear el Gateway |
| [x weixin bot service log](#x-weixin-bot-service-log) | Mostrar el registro del servicio Gateway |


### x weixin bot service start

Iniciar el servicio Gateway


- **Uso**:

```sh
x weixin bot service start
```

### x weixin bot service stop

Detener el servicio Gateway


- **Uso**:

```sh
x weixin bot service stop
```

### x weixin bot service restart

Reiniciar el servicio Gateway


- **Uso**:

```sh
x weixin bot service restart
```

### x weixin bot service status

Mostrar el estado del servicio Gateway y sondear el Gateway


- **Uso**:

```sh
x weixin bot service status
```

### x weixin bot service log

Mostrar el registro del servicio Gateway


- **Uso**:

```sh
x weixin bot service log
```

### x weixin bot data

Obtener los registros de chat del bot de WeChat


- **Ejemplos**:

Mostrar la ruta del archivo de datos

```sh
x weixin bot data which
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x weixin bot data which](#x-weixin-bot-data-which) | Mostrar la ruta del archivo de datos |


### x weixin bot data which

Mostrar la ruta del archivo de datos


- **Uso**:

```sh
x weixin bot data which
```