---
url: /pt-br/mod/dingtalk/bot.md
---
# x dingtalk bot

Enviar mensagens usando um bot de grupo do Dingtalk

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x dingtalk bot send](#x-dingtalk-bot-send) | Enviar mensagens usando um bot de grupo do Dingtalk |


### x dingtalk bot send

Enviar mensagens usando um bot de grupo do Dingtalk


- **Exemplo**:

Enviar mensagens de texto para o grupo do Dingtalk

```sh
x dingtalk bot send --text "x-cmd 新版本发布成功"
```

Enviar mensagens do tipo markdown para o seu grupo do Dingtalk

```sh
x dingtalk bot send --markdown --title "A Test" "## x-cmd 新版本发布成功\n v1.0.0"
```

Será enviada uma mensagem com o título "Demo of Dingtalk", com um link para "https://x-cmd.com/mod/dingtalk"

```sh
x dingtalk bot send --richtext --card "Demo of Dingtalk" "https://x-cmd.com/mod/dingtalk" 'https://www.x-cmd.com/data-image/mod/ps.webp'

```

- **Uso**:

```sh
x dingtalk bot send [OPTIONS] [FLAGS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--raw` |  | enviar json bruto |
| `--text` |  | Enviar mensagens do tipo texto |
| `--markdown` |  | Enviar mensagens do tipo markdown |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--link` | Enviar mensagens do tipo link |
| `--richtext` | Enviar mensagens de texto rico |
| `--sing_action` | Enviar uma mensagem ActionCard de salto geral |
| `--multi_action` | Enviar uma mensagem ActionCard de salto independente |
