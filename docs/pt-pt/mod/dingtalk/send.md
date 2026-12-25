---
url: /pt-pt/mod/dingtalk/send.md
---
# x dingtalk send

Enviar mensagens usando um bot de grupo do Dingtalk (equivalente a `x dingtalk bot send`)

## Exemplos

Enviar mensagens de texto para o grupo do Dingtalk

```sh
x dingtalk send --text "x-cmd 新版本发布成功"
```

Enviar mensagens do tipo markdown para o teu grupo do Dingtalk

```sh
x dingtalk send --markdown --title "A Test" "## x-cmd 新版本发布成功\n v1.0.0"
```

Será enviada uma mensagem com o título "Demo of Dingtalk", com uma ligação para "https://x-cmd.com/mod/dingtalk"

```sh
x dingtalk send --richtext --card "Demo of Dingtalk" "https://x-cmd.com/mod/dingtalk" 'https://www.x-cmd.com/data-image/mod/ps.webp'

```

## Utilização

```sh
x dingtalk send [OPTIONS] [FLAGS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--raw` |  | enviar json em bruto |
| `--text` |  | Enviar mensagens do tipo texto |
| `--markdown` |  | Enviar mensagens do tipo markdown |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--link` | Enviar mensagens do tipo ligação |
| `--richtext` | Enviar mensagens de texto rico |
| `--sing_action` | Enviar uma mensagem ActionCard de redirecionamento geral |
| `--multi_action` | Enviar uma mensagem ActionCard de redirecionamento independente |
