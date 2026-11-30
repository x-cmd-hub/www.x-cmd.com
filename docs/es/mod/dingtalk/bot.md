---
url: /es/mod/dingtalk/bot.md
---
# x dingtalk bot

Enviar mensajes usando un bot de grupo de Dingtalk

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x dingtalk bot send](#x-dingtalk-bot-send) | Enviar mensajes usando un bot de grupo de Dingtalk |


### x dingtalk bot send

Enviar mensajes usando un bot de grupo de Dingtalk


- **Ejemplos**:

Enviar mensajes de texto al grupo de Dingtalk

```sh
x dingtalk bot send --text "x-cmd 新版本发布成功"
```

Enviar mensajes de tipo markdown a su grupo de Dingtalk

```sh
x dingtalk bot send --markdown --title "A Test" "## x-cmd 新版本发布成功\n v1.0.0"
```

Se enviará un mensaje con el título "Demo of Dingtalk", con un enlace a "https://x-cmd.com/mod/dingtalk"

```sh
x dingtalk bot send --richtext --card "Demo of Dingtalk" "https://x-cmd.com/mod/dingtalk" 'https://www.x-cmd.com/data-image/mod/ps.webp'

```

- **Uso**:

```sh
x dingtalk bot send [OPTIONS] [FLAGS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--raw` |  | enviar json sin procesar |
| `--text` |  | Enviar mensajes de tipo texto |
| `--markdown` |  | Enviar mensajes de tipo markdown |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--link` | Enviar mensajes de tipo enlace |
| `--richtext` | Enviar mensajes de texto enriquecido |
| `--sing_action` | Enviar un mensaje ActionCard de salto general |
| `--multi_action` | Enviar un mensaje ActionCard de salto independiente |
