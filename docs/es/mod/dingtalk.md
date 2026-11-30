---
url: /es/mod/dingtalk.md
---
# x dingtalk

Use x dingtalk para enviar mensajes a su grupo de Dingtalk. El primer uso requiere configurar la URL del webhook.


::: tip Instrucciones para obtener la URL del webhook para el bot de grupo de Dingtalk: https://open.dingtalk.com/document/orgapp/custom-robot-access#title-jfe-yo9-jl2
- En el entorno interactivo puede usar `x dingtalk init` para inicializar la configuración. La configuración se guardará localmente.
- También puede ejecutar el comando `x dingtalk --cfg webhook=<webhook_url>` para añadir la URL del webhook.
:::


## Ejemplos

configurar la URL del webhook

```sh
x dingtalk --cfg webhook=<webhook>
```

Enviar mensajes de texto al grupo de Dingtalk

```sh
x dingtalk send --text "x-cmd 新版本发布成功"
```

Enviar mensajes de tipo markdown a su grupo de Dingtalk

```sh
x dingtalk send --markdown --title "A Test" "## x-cmd 新版本发布成功\n v1.0.0"
```

Se enviará un mensaje con el título "Demo of Dingtalk", con un enlace a "https://x-cmd.com/mod/dingtalk"

```sh
x dingtalk send --richtext --card "Demo of Dingtalk" "https://x-cmd.com/mod/dingtalk" 'https://www.x-cmd.com/data-image/mod/ps.webp'

```

## Uso

```sh
x dingtalk [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--cfg` |  | Gestionar la configuración de Dingtalk |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--cur` | Gestión de valores predeterminados de la sesión actual |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x dingtalk send](/es/mod/dingtalk/send.md) | Enviar mensajes usando un bot de grupo de Dingtalk (equivalente a `x dingtalk bot send`) |
| [x dingtalk bot](/es/mod/dingtalk/bot.md) | Enviar mensajes usando un bot de grupo de Dingtalk |
| [x dingtalk init](/es/mod/dingtalk/init.md) | Inicializar la configuración en modo interactivo |
