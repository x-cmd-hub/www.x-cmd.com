---
url: /pt-br/mod/qywx.md
---
# x qywx

Enviar e ouvir mensagens do WXwork usando x qywx.


::: tip Bot de webhook (x qywx bot)
Uso: notificações unidirecionais para grupos, por exemplo notificações de compilação CI/CD (GitHub Actions), alertas de monitoramento de servidores

Configuração: https://x-cmd.com/mod/qywx/cookbook-1
:::

::: tip Bot inteligente (x qywx abot)
Uso: enviar e receber mensagens por meio de um serviço de escuta em segundo plano via WebSocket

A configuração inicial requer bot_id e bot_secret (da criação de um aplicativo na Plataforma Aberta do WXwork)

Comando de configuração: x qywx --cfg bot_id=&lt;id&gt; bot_secret=&lt;secret&gt;
:::

::: tip Integrar o claw como assistente privado de IA:
1. Configurar bot_id e bot_secret
2. Iniciar o serviço de escuta em segundo plano do WXwork: x qywx abot service start
3. Iniciar o x claw para integrá-lo ao WXwork: x claw start --qywx
:::


## Exemplo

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

Iniciar o modo REPL interativo, executando as mensagens como comandos e retornando a saída

```sh
x qywx react --runner repl
```

## Uso

```sh
x qywx [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--cfg` |  | gerenciar a configuração do Qywx |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--cur` | gerenciamento de valores padrão da sessão atual |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x qywx send](/pt-br/mod/qywx/send.md) | Enviar mensagens usando o bot de grupo do WXwork (equivalente a `x qywx bot send`) |
| [x qywx bot](/pt-br/mod/qywx/bot.md) | Enviar mensagens usando o bot de grupo do WXwork |
| [x qywx abot](/pt-br/mod/qywx/abot.md) | Enviar mensagens e gerenciar o serviço de escuta usando o bot inteligente do WXwork |
| [x qywx react](/pt-br/mod/qywx/react.md) | Ouvir mensagens do WXwork e responder automaticamente conforme o modo especificado |
| [x qywx listen](/pt-br/mod/qywx/listen.md) | Ouvir mensagens do WXwork via conexão longa WebSocket |
| [x qywx init](/pt-br/mod/qywx/init.md) | Inicializar a configuração usando o modo interativo |
