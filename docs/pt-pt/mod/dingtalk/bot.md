---
url: /pt-pt/mod/dingtalk/bot.md
---
# x dingtalk bot

Enviar mensagens usando um bot de grupo do Dingtalk

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x dingtalk bot send](#x-dingtalk-bot-send) | Enviar mensagens usando um bot de grupo do Dingtalk |


### x dingtalk bot send

Enviar mensagens usando um bot de grupo do Dingtalk


- **Exemplos**:

Enviar mensagens de texto para o grupo do Dingtalk

```sh
x dingtalk bot send --text "x-cmd 新版本发布成功"
```

Enviar mensagens do tipo markdown para o teu grupo do Dingtalk

```sh
x dingtalk bot send --markdown --title "A Test" "## x-cmd 新版本发布成功\n v1.0.0"
```

Será enviada uma mensagem com o título "Demo of Dingtalk", com uma ligação para "https://x-cmd.com/mod/dingtalk"

```sh
x dingtalk bot send --richtext --card "Demo of Dingtalk" "https://x-cmd.com/mod/dingtalk" 'https://www.x-cmd.com/data-image/mod/ps.webp'

```

- **Utilização**:

```sh
x dingtalk bot send [OPTIONS] [FLAGS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--raw` |  | enviar json em bruto |
| `--text` |  | Enviar mensagens do tipo texto |
| `--markdown` |  | Enviar mensagens do tipo markdown |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--link` | Enviar mensagens do tipo ligação |
| `--richtext` | Enviar mensagens de texto rico |
| `--sing_action` | Enviar uma mensagem ActionCard de redirecionamento geral |
| `--multi_action` | Enviar uma mensagem ActionCard de redirecionamento independente |
