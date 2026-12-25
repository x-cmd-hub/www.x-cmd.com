---
url: /pt-pt/mod/discord.md
---
# x discord

Usa x discord para enviar mensagens ao teu grupo do Discord. A primeira utilização requer configurar o url do webhook.


::: tip Instruções para obter o url do webhook para o bot de grupo do Discord:  https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks
- No ambiente interativo usa `x discord init` para inicializar a configuração. A configuração será guardada localmente.
- Executa o comando `x discord --cfg webhook=<webhook_url>` para adicionar o url do webhook.
:::


## Exemplos

Enviar mensagens de texto para o teu discord

```sh
x discord send <content>
```

## Utilização

```sh
x discord [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--cfg` |  | Gerir a configuração do Discord |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--cur` | Gestão dos valores predefinidos da sessão atual |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x discord send](/pt-pt/mod/discord/send.md) | Enviar mensagens |
| [x discord bot](/pt-pt/mod/discord/bot.md) | Enviar mensagens |
| [x discord init](/pt-pt/mod/discord/init.md) | Inicializar a configuração no modo interativo |
