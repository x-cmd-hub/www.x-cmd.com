---
url: /pt-pt/mod/dingtalk.md
---
# x dingtalk

Usa x dingtalk para enviar mensagens ao teu grupo do Dingtalk. A primeira utilização exige configurar o URL do webhook.


::: tip Instruções para obter o URL do webhook do bot de grupo do Dingtalk: https://open.dingtalk.com/document/orgapp/custom-robot-access#title-jfe-yo9-jl2
- No ambiente interativo podes usar `x dingtalk init` para inicializar a configuração. A configuração será guardada localmente.
- Também é possível executar o comando `x dingtalk --cfg webhook=<webhook_url>` para adicionar o URL do webhook.
:::


## Exemplos

definir o URL do webhook

```sh
x dingtalk --cfg webhook=<webhook>
```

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
x dingtalk [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--cfg` |  | Gerir a configuração do Dingtalk |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--cur` | Gestão dos valores predefinidos da sessão atual |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x dingtalk send](/pt-pt/mod/dingtalk/send.md) | Enviar mensagens usando um bot de grupo do Dingtalk (equivalente a `x dingtalk bot send`) |
| [x dingtalk bot](/pt-pt/mod/dingtalk/bot.md) | Enviar mensagens usando um bot de grupo do Dingtalk |
| [x dingtalk init](/pt-pt/mod/dingtalk/init.md) | Inicializar a configuração no modo interativo |
