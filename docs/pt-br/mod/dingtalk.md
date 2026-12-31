---
url: /pt-br/mod/dingtalk.md
---
# x dingtalk

Use x dingtalk para enviar mensagens ao seu grupo do Dingtalk. O primeiro uso exige configurar a URL do webhook.


::: tip Instruções para obter a URL do webhook do bot de grupo do Dingtalk: https://open.dingtalk.com/document/orgapp/custom-robot-access#title-jfe-yo9-jl2
- No ambiente interativo você pode usar `x dingtalk init` para inicializar a configuração. A configuração será salva localmente.
- Também é possível executar o comando `x dingtalk --cfg webhook=<webhook_url>` para adicionar a URL do webhook.
:::


## Exemplo

definir a URL do webhook

```sh
x dingtalk --cfg webhook=<webhook>
```

Enviar mensagens de texto para o grupo do Dingtalk

```sh
x dingtalk send --text "x-cmd 新版本发布成功"
```

Enviar mensagens do tipo markdown para o seu grupo do Dingtalk

```sh
x dingtalk send --markdown --title "A Test" "## x-cmd 新版本发布成功\n v1.0.0"
```

Será enviada uma mensagem com o título "Demo of Dingtalk", com um link para "https://x-cmd.com/mod/dingtalk"

```sh
x dingtalk send --richtext --card "Demo of Dingtalk" "https://x-cmd.com/mod/dingtalk" 'https://www.x-cmd.com/data-image/mod/ps.webp'

```

## Uso

```sh
x dingtalk [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--cfg` |  | Gerenciar a configuração do Dingtalk |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--cur` | Gerenciamento de valores padrão da sessão atual |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x dingtalk send](/pt-br/mod/dingtalk/send.md) | Enviar mensagens usando um bot de grupo do Dingtalk (equivalente a `x dingtalk bot send`) |
| [x dingtalk bot](/pt-br/mod/dingtalk/bot.md) | Enviar mensagens usando um bot de grupo do Dingtalk |
| [x dingtalk init](/pt-br/mod/dingtalk/init.md) | Inicializar a configuração no modo interativo |
