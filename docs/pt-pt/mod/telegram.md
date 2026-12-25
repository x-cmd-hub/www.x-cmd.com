---
url: /pt-pt/mod/telegram.md
---
# x telegram

Usa `x telegram` para enviar mensagens ao teu grupo ou canal do Telegram. A primeira utilização exige configurar o token do bot.


::: tip Bot de grupo (x telegram bot)
Caso de utilização: notificações unidirecionais para grupos/canais, por exemplo, notificações de compilação de CI/CD, alertas de monitorização de servidores

A configuração inicial requer o token do bot

Comando de configuração: x telegram --cfg token=&lt;token&gt;

Guia de configuração: https://core.telegram.org/bots#how-do-i-create-a-bot
:::

::: tip Integra o x claw como assistente de IA privado:
1. Configura o token do bot
2. Inicia o serviço de gateway do Telegram: x telegram bot service start
3. Inicia o x claw com o Telegram: x claw start --telegram
:::


## Exemplos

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

Mostrar o estado do serviço de gateway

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

## Utilização

```sh
x telegram [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--cfg` |  | Gerir a configuração do Telegram |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--cur` | Gestão dos valores predefinidos da sessão atual |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x telegram send](/pt-pt/mod/telegram/send.md) | Enviar mensagens usando um bot de grupo do Telegram (equivalente a `x telegram bot send`) |
| [x telegram bot](/pt-pt/mod/telegram/bot.md) | Enviar mensagens usando um bot de grupo do Telegram |
| [x telegram listen](/pt-pt/mod/telegram/listen.md) | Sondagem longa de mensagens do Telegram |
| [x telegram parse](/pt-pt/mod/telegram/parse.md) | Analisar mensagens do Telegram e descarregar automaticamente os ficheiros multimédia |
| [x telegram init](/pt-pt/mod/telegram/init.md) | Inicializar a configuração no modo interativo |
| [x telegram react](/pt-pt/mod/telegram/react.md) | Escutar mensagens do Telegram e responder automaticamente com base no modo especificado |
