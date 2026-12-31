---
url: /pt-br/mod/discord.md
---
# x discord

Use x discord para enviar mensagens ao seu grupo do Discord. O primeiro uso requer configurar a url do webhook.


::: tip Instruções para obter a url do webhook para o bot de grupo do Discord:  https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks
- No ambiente interativo use `x discord init` para inicializar a configuração. A configuração será salva localmente.
- Execute o comando `x discord --cfg webhook=<webhook_url>` para adicionar a url do webhook.
:::


## Exemplo

Enviar mensagens de texto para o seu discord

```sh
x discord send <content>
```

## Uso

```sh
x discord [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--cfg` |  | Gerenciar a configuração do Discord |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--cur` | Gerenciamento dos valores padrão da sessão atual |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x discord send](/pt-br/mod/discord/send.md) | Enviar mensagens |
| [x discord bot](/pt-br/mod/discord/bot.md) | Enviar mensagens |
| [x discord init](/pt-br/mod/discord/init.md) | Inicializar a configuração no modo interativo |
