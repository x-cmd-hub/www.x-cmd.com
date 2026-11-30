---
url: /es/mod/weixin.md
---
# x weixin

Use x weixin para enviar mensajes al clawbot de WeChat. El primer uso requiere configurar el inicio de sesión con código QR.


::: tip
- En el entorno interactivo, use `x weixin login` para iniciar sesión con un código QR. Las credenciales se guardarán localmente.
- Ejecute `x weixin --cfg bot_token=<bot_token>` para configurar directamente el token del bot.
:::


## Ejemplos

Iniciar sesión en el bot de WeChat mediante código QR

```sh
x weixin login
```

Comenzar a escuchar mensajes

```sh
x weixin listen poll
```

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

Iniciar el modo REPL interactivo, ejecutar los mensajes como comandos y devolver la salida

```sh
x weixin react --runner repl
```

Analizar los 10 registros de mensajes más recientes (incluida descarga y descifrado de medios)

```sh
x weixin parse 1:10
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x weixin bot](/es/mod/weixin/bot.md) | Funcionalidad del bot de WeChat |
| [x weixin send](/es/mod/weixin/send.md) | Enviar mensajes al bot de WeChat (atajo de 'x weixin bot send') |
| [x weixin login](/es/mod/weixin/login.md) | Iniciar sesión en el bot de WeChat mediante código QR |
| [x weixin listen](/es/mod/weixin/listen.md) | Sondeo largo de mensajes de WeChat |
| [x weixin parse](/es/mod/weixin/parse.md) | Analizar mensajes de WeChat, descargando y descifrando automáticamente los archivos multimedia |
| [x weixin react](/es/mod/weixin/react.md) | Escuchar mensajes de WeChat y responder automáticamente según el modo especificado |
| [x weixin --cur](/es/mod/weixin/--cur.md) | Gestión de valores predeterminados de la sesión actual |
| [x weixin --cfg](/es/mod/weixin/--cfg.md) | Gestión de la configuración de WeChat |
