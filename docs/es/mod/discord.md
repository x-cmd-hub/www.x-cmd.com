---
url: /es/mod/discord.md
---
# x discord

Usa x discord para enviar mensajes a tu grupo de Discord. El primer uso requiere configurar la url del webhook.


::: tip Instrucciones para obtener la url del webhook para el bot de grupo de Discord:  https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks
- En el entorno interactivo usa `x discord init` para inicializar la configuración. La configuración se guardará localmente.
- Ejecuta el comando `x discord --cfg webhook=<webhook_url>` para añadir la url del webhook.
:::


## Ejemplos

Enviar mensajes de texto a tu discord

```sh
x discord send <content>
```

## Uso

```sh
x discord [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--cfg` |  | Gestionar la configuración de Discord |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--cur` | Gestión de valores por defecto de la sesión actual |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x discord send](/es/mod/discord/send.md) | Enviar mensajes |
| [x discord bot](/es/mod/discord/bot.md) | Enviar mensajes |
| [x discord init](/es/mod/discord/init.md) | Inicializar la configuración en modo interactivo |
