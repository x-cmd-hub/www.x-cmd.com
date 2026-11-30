---
url: /es/mod/telegram.md
---
# x telegram

Usa `x telegram` para enviar mensajes a tu grupo o canal de Telegram. El primer uso requiere configurar el token del bot.


::: tip Bot de grupo (x telegram bot)
Caso de uso: notificaciones unidireccionales a grupos/canales, por ejemplo, notificaciones de compilación de CI/CD, alertas de supervisión de servidores

La configuración inicial requiere el token del bot

Comando de configuración: x telegram --cfg token=&lt;token&gt;

Guía de configuración: https://core.telegram.org/bots#how-do-i-create-a-bot
:::

::: tip Integra x claw como asistente privado de IA:
1. Configura el token del bot
2. Inicia el servicio gateway de Telegram: x telegram bot service start
3. Inicia x claw con Telegram: x claw start --telegram
:::


## Ejemplos

Inicializar la configuración en modo interactivo

```sh
x telegram init
```

Establecer el token del bot de grupo

```sh
x telegram --cfg token=<token>
```

Enviar mensajes de texto al grupo de Telegram

```sh
x telegram send --text "x-cmd v1.0 released successfully"
```

Enviar mensajes de texto al canal de Telegram

```sh
x telegram send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

Enviar imágenes a.png al grupo de Telegram

```sh
x telegram send --image --chatid "-967810017" --file_path ./a.png
```

Iniciar el servicio gateway de Telegram

```sh
x telegram bot service start
```

Mostrar el estado del servicio gateway

```sh
x telegram bot service status
```

Mostrar el registro del servicio gateway

```sh
x telegram bot service log
```

Detener el servicio gateway

```sh
x telegram bot service stop
```

## Uso

```sh
x telegram [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--cfg` |  | Administrar la configuración de Telegram |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--cur` | Gestión de los valores predeterminados de la sesión actual |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x telegram send](/es/mod/telegram/send.md) | Enviar mensajes usando un bot de grupo de Telegram (equivalente a `x telegram bot send`) |
| [x telegram bot](/es/mod/telegram/bot.md) | Enviar mensajes usando un bot de grupo de Telegram |
| [x telegram listen](/es/mod/telegram/listen.md) | Sondeo largo de mensajes de Telegram |
| [x telegram parse](/es/mod/telegram/parse.md) | Analizar mensajes de Telegram y descargar automáticamente los archivos multimedia |
| [x telegram init](/es/mod/telegram/init.md) | Inicializar la configuración en modo interactivo |
| [x telegram react](/es/mod/telegram/react.md) | Escuchar mensajes de Telegram y responder automáticamente según el modo especificado |
