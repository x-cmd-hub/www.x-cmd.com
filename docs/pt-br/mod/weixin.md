---
url: /pt-br/mod/weixin.md
---
# x weixin

Use x weixin para enviar mensagens ao clawbot do WeChat. O primeiro uso exige configurar o login por código QR.


::: tip
- No ambiente interativo, use `x weixin login` para entrar via código QR. As credenciais serão salvas localmente.
- Execute `x weixin --cfg bot_token=<bot_token>` para definir diretamente o token do bot.
:::


## Exemplo

Entrar no bot do WeChat via código QR

```sh
x weixin login
```

Começar a escutar mensagens

```sh
x weixin listen poll
```

Enviar mensagem de texto para o bot do WeChat

```sh
x weixin send --text "Hello from WeChat bot"
```

Enviar imagem para o bot do WeChat

```sh
x weixin send --image /path/to/image.jpg
```

Enviar arquivo para o bot do WeChat

```sh
x weixin send --file /path/to/file.pdf
```

Iniciar o modo REPL interativo, executando mensagens como comandos e retornando a saída

```sh
x weixin react --runner repl
```

Analisar os 10 registros de mensagens mais recentes (incluindo download e descriptografia de mídia)

```sh
x weixin parse 1:10
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x weixin bot](/pt-br/mod/weixin/bot.md) | Funcionalidade do bot do WeChat |
| [x weixin send](/pt-br/mod/weixin/send.md) | Enviar mensagens para o bot do WeChat (atalho para 'x weixin bot send') |
| [x weixin login](/pt-br/mod/weixin/login.md) | Entrar no bot do WeChat via código QR |
| [x weixin listen](/pt-br/mod/weixin/listen.md) | Long polling de mensagens do WeChat |
| [x weixin parse](/pt-br/mod/weixin/parse.md) | Analisar mensagens do WeChat, baixando e descriptografando automaticamente os arquivos de mídia |
| [x weixin react](/pt-br/mod/weixin/react.md) | Escutar mensagens do WeChat e responder automaticamente conforme o modo especificado |
| [x weixin --cur](/pt-br/mod/weixin/--cur.md) | Gerenciamento de valores padrão da sessão atual |
| [x weixin --cfg](/pt-br/mod/weixin/--cfg.md) | Gerenciamento da configuração do WeChat |
