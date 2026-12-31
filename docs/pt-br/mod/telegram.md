---
url: /pt-br/mod/telegram.md
---
# x telegram

Use `x telegram` para enviar mensagens ao seu grupo ou canal do Telegram. O primeiro uso exige configurar o token do bot.


::: tip Bot de grupo (x telegram bot)
Caso de uso: notificações unidirecionais para grupos/canais, por exemplo, notificações de compilação de CI/CD, alertas de monitoramento de servidores

A configuração inicial requer o token do bot

Comando de configuração: x telegram --cfg token=&lt;token&gt;

Guia de configuração: https://core.telegram.org/bots#how-do-i-create-a-bot
:::

::: tip Integre o x claw como assistente de IA privado:
1. Configure o token do bot
2. Inicie o serviço de gateway do Telegram: x telegram bot service start
3. Inicie o x claw com o Telegram: x claw start --telegram
:::


## Exemplo

Inicializar a configuração no modo interativo

```sh
x telegram init
```

Definir o token do bot de grupo

```sh
x telegram --cfg token=<token>
```

Enviar mensagens de texto para o grupo do Telegram

```sh
x telegram send --text "x-cmd v1.0 released successfully"
```

Enviar mensagens de texto para o canal do Telegram

```sh
x telegram send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

Enviar imagens a.png para o grupo do Telegram

```sh
x telegram send --image --chatid "-967810017" --file_path ./a.png
```

Iniciar o serviço de gateway do Telegram

```sh
x telegram bot service start
```

Mostrar o status do serviço de gateway

```sh
x telegram bot service status
```

Mostrar o log do serviço de gateway

```sh
x telegram bot service log
```

Parar o serviço de gateway

```sh
x telegram bot service stop
```

## Uso

```sh
x telegram [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--cfg` |  | Gerenciar a configuração do Telegram |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--cur` | Gerenciamento de valores padrão da sessão atual |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x telegram send](/pt-br/mod/telegram/send.md) | Enviar mensagens usando um bot de grupo do Telegram (equivalente a `x telegram bot send`) |
| [x telegram bot](/pt-br/mod/telegram/bot.md) | Enviar mensagens usando um bot de grupo do Telegram |
| [x telegram listen](/pt-br/mod/telegram/listen.md) | Sondagem longa de mensagens do Telegram |
| [x telegram parse](/pt-br/mod/telegram/parse.md) | Analisar mensagens do Telegram e baixar automaticamente os arquivos de mídia |
| [x telegram init](/pt-br/mod/telegram/init.md) | Inicializar a configuração no modo interativo |
| [x telegram react](/pt-br/mod/telegram/react.md) | Escutar mensagens do Telegram e responder automaticamente com base no modo especificado |
