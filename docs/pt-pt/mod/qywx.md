---
url: /pt-pt/mod/qywx.md
---
# x qywx

Enviar e escutar mensagens do WXwork usando x qywx.


::: tip Bot de webhook (x qywx bot)
Utilização: notificações unidirecionais para grupos, por exemplo notificações de compilação CI/CD (GitHub Actions), alertas de monitorização de servidores

Configuração: https://x-cmd.com/mod/qywx/cookbook-1
:::

::: tip Bot inteligente (x qywx abot)
Utilização: enviar e receber mensagens através de um serviço de escuta em segundo plano via WebSocket

A configuração inicial requer bot_id e bot_secret (da criação de uma aplicação na Plataforma Aberta do WXwork)

Comando de configuração: x qywx --cfg bot_id=&lt;id&gt; bot_secret=&lt;secret&gt;
:::

::: tip Integrar o claw como assistente privado de IA:
1. Configurar bot_id e bot_secret
2. Iniciar o serviço de escuta em segundo plano do WXwork: x qywx abot service start
3. Iniciar o x claw para o integrar no WXwork: x claw start --qywx
:::


## Exemplos

Inicializar a configuração no modo interativo

```sh
x qywx init
```

Enviar mensagens de texto para o grupo do WXwork

```sh
x qywx send --text "x-cmd 新版本发布成功"
```

Enviar mensagens de texto usando o bot inteligente

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

Iniciar o serviço de escuta do bot inteligente

```sh
x qywx abot service start
```

Parar o serviço de escuta

```sh
x qywx abot service stop
```

Iniciar o modo REPL interativo, executando as mensagens como comandos e devolvendo a saída

```sh
x qywx react --runner repl
```

## Utilização

```sh
x qywx [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--cfg` |  | gerir a configuração do Qywx |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--cur` | gestão de valores predefinidos da sessão atual |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x qywx send](/pt-pt/mod/qywx/send.md) | Enviar mensagens usando o bot de grupo do WXwork (equivalente a `x qywx bot send`) |
| [x qywx bot](/pt-pt/mod/qywx/bot.md) | Enviar mensagens usando o bot de grupo do WXwork |
| [x qywx abot](/pt-pt/mod/qywx/abot.md) | Enviar mensagens e gerir o serviço de escuta usando o bot inteligente do WXwork |
| [x qywx react](/pt-pt/mod/qywx/react.md) | Escutar mensagens do WXwork e responder automaticamente conforme o modo especificado |
| [x qywx listen](/pt-pt/mod/qywx/listen.md) | Escutar mensagens do WXwork via ligação longa WebSocket |
| [x qywx init](/pt-pt/mod/qywx/init.md) | Inicializar a configuração usando o modo interativo |
