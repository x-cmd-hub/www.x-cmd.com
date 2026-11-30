---
url: /es/mod/qywx/abot.md
---
# x qywx abot

Enviar mensajes y gestionar el servicio de escucha usando el bot inteligente de WXwork

## Ejemplos

Enviar mensajes de texto usando el bot inteligente

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

Iniciar el servicio de escucha del bot inteligente

```sh
x qywx abot service start
```

Mostrar la ruta del archivo de datos del chat especificado

```sh
x qywx abot data which <chat_id>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x qywx abot send](#x-qywx-abot-send) | Enviar mensajes usando el bot inteligente de WXwork |
| [x qywx abot service](#x-qywx-abot-service) | Gestionar el servicio de escucha del bot inteligente |
| [x qywx abot data](#x-qywx-abot-data) | Gestionar los archivos de datos del bot inteligente |


### x qywx abot send

Enviar mensajes usando el bot inteligente de WXwork


- **Ejemplos**:

Enviar un mensaje de texto al chat especificado

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

Enviar un mensaje de imagen al chat especificado

```sh
x qywx abot send --image --chatid <chat_id> /path/to/image.png
```

Enviar un archivo al chat especificado

```sh
x qywx abot send --file --chatid <chat_id> /path/to/file.pdf
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x qywx abot send --text](#x-qywx-abot-send-text) | Enviar mensajes de texto |
| [x qywx abot send --image](#x-qywx-abot-send-image) | Enviar mensajes de imagen |
| [x qywx abot send --file](#x-qywx-abot-send-file) | Enviar archivos |


### x qywx abot send --text

Enviar mensajes de texto


- **Uso**:

```sh
x qywx abot send --text [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | ID de chat |
| `--chat_type` 0&#124;1&#124;2 | Tipo de chat. 1: privado; 2: grupo; 0 o vacío: compatible |


### x qywx abot send --image

Enviar mensajes de imagen


- **Uso**:

```sh
x qywx abot send --image [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | ID de chat |
| `--chat_type` 0&#124;1&#124;2 | Tipo de chat. 1: privado; 2: grupo; 0 o vacío: compatible |


### x qywx abot send --file

Enviar archivos


- **Uso**:

```sh
x qywx abot send --file [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | ID de chat |
| `--chat_type` 0&#124;1&#124;2 | Tipo de chat. 1: privado; 2: grupo; 0 o vacío: compatible |


### x qywx abot service

Gestionar el servicio de escucha del bot inteligente


- **Ejemplos**:

Iniciar el servicio de escucha

```sh
x qywx abot service start
```

Detener el servicio de escucha

```sh
x qywx abot service stop
```

Comprobar el estado del servicio

```sh
x qywx abot service status
```

Ver los registros del servicio

```sh
x qywx abot service log <chat_id>
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x qywx abot service start](#x-qywx-abot-service-start) | Iniciar el servicio de escucha del bot inteligente |
| [x qywx abot service stop](#x-qywx-abot-service-stop) | Detener el servicio de escucha del bot inteligente |
| [x qywx abot service restart](#x-qywx-abot-service-restart) | Reiniciar el servicio de escucha del bot inteligente |
| [x qywx abot service status](#x-qywx-abot-service-status) | Mostrar el estado del servicio de escucha del bot inteligente |
| [x qywx abot service log](#x-qywx-abot-service-log) | Mostrar los registros del servicio de escucha del bot inteligente |


### x qywx abot service start

Iniciar el servicio de escucha del bot inteligente


- **Uso**:

```sh
x qywx abot service start
```

### x qywx abot service stop

Detener el servicio de escucha del bot inteligente


- **Uso**:

```sh
x qywx abot service stop
```

### x qywx abot service restart

Reiniciar el servicio de escucha del bot inteligente


- **Uso**:

```sh
x qywx abot service restart
```

### x qywx abot service status

Mostrar el estado del servicio de escucha del bot inteligente


- **Uso**:

```sh
x qywx abot service status
```

### x qywx abot service log

Mostrar los registros del servicio de escucha del bot inteligente


- **Uso**:

```sh
x qywx abot service log
```

### x qywx abot data

Gestionar los archivos de datos del bot inteligente


- **Ejemplos**:

Mostrar la ruta del archivo de datos del chat especificado

```sh
x qywx abot data which <chat_id>
```

- **Uso**:

```sh
x qywx abot data
```