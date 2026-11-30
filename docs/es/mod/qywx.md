---
url: /es/mod/qywx.md
---
# x qywx

Enviar y recibir mensajes de WXwork usando x qywx.


::: tip Bot de webhook (x qywx bot)
Uso: notificaciones unidireccionales a grupos, por ejemplo notificaciones de compilación CI/CD (GitHub Actions), alertas de monitorización de servidores

Configuración: https://x-cmd.com/mod/qywx/cookbook-1
:::

::: tip Bot inteligente (x qywx abot)
Uso: enviar y recibir mensajes mediante un servicio de escucha en segundo plano por WebSocket

La configuración inicial requiere bot_id y bot_secret (de la creación de una aplicación en la Plataforma Abierta de WXwork)

Comando de configuración: x qywx --cfg bot_id=&lt;id&gt; bot_secret=&lt;secret&gt;
:::

::: tip Integrar con claw como asistente privado de IA:
1. Configurar bot_id y bot_secret
2. Iniciar el servicio de escucha en segundo plano de WXwork: x qywx abot service start
3. Iniciar x claw para integrarlo con WXwork: x claw start --qywx
:::


## Ejemplos

Inicializar la configuración en modo interactivo

```sh
x qywx init
```

Enviar mensajes de texto al grupo de WXwork

```sh
x qywx send --text "x-cmd 新版本发布成功"
```

Enviar mensajes de texto usando el bot inteligente

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

Iniciar el servicio de escucha del bot inteligente

```sh
x qywx abot service start
```

Detener el servicio de escucha

```sh
x qywx abot service stop
```

Iniciar el modo REPL interactivo, ejecutando los mensajes como comandos y devolviendo la salida

```sh
x qywx react --runner repl
```

## Uso

```sh
x qywx [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--cfg` |  | Gestionar la configuración de Qywx |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--cur` | gestión de valores por defecto de la sesión actual |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x qywx send](/es/mod/qywx/send.md) | Enviar mensajes usando el bot de grupo de WXwork (equivalente a `x qywx bot send`) |
| [x qywx bot](/es/mod/qywx/bot.md) | Enviar mensajes usando el bot de grupo de WXwork |
| [x qywx abot](/es/mod/qywx/abot.md) | Enviar mensajes y gestionar el servicio de escucha usando el bot inteligente de WXwork |
| [x qywx react](/es/mod/qywx/react.md) | Escuchar mensajes de WXwork y responder automáticamente según el modo especificado |
| [x qywx listen](/es/mod/qywx/listen.md) | Escuchar mensajes de WXwork mediante una conexión larga WebSocket |
| [x qywx init](/es/mod/qywx/init.md) | Inicializar la configuración en modo interactivo |
