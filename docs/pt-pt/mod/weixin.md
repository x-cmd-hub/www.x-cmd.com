---
url: /pt-pt/mod/weixin.md
---
# x weixin

Usa x weixin para enviar mensagens ao clawbot do WeChat. A primeira utilização exige configurar o login por código QR.


::: tip
- No ambiente interativo, usa `x weixin login` para entrar através de código QR. As credenciais serão guardadas localmente.
- Executa `x weixin --cfg bot_token=<bot_token>` para definir diretamente o token do bot.
:::


## Exemplos

Entrar no bot do WeChat através de código QR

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

Enviar ficheiro para o bot do WeChat

```sh
x weixin send --file /path/to/file.pdf
```

Iniciar o modo REPL interativo, executando mensagens como comandos e devolvendo a saída

```sh
x weixin react --runner repl
```

Analisar os 10 registos de mensagens mais recentes (incluindo download e decifragem de multimédia)

```sh
x weixin parse 1:10
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x weixin bot](/pt-pt/mod/weixin/bot.md) | Funcionalidade do bot do WeChat |
| [x weixin send](/pt-pt/mod/weixin/send.md) | Enviar mensagens para o bot do WeChat (atalho para 'x weixin bot send') |
| [x weixin login](/pt-pt/mod/weixin/login.md) | Entrar no bot do WeChat através de código QR |
| [x weixin listen](/pt-pt/mod/weixin/listen.md) | Long polling de mensagens do WeChat |
| [x weixin parse](/pt-pt/mod/weixin/parse.md) | Analisar mensagens do WeChat, descarregando e decifrando automaticamente os ficheiros multimédia |
| [x weixin react](/pt-pt/mod/weixin/react.md) | Escutar mensagens do WeChat e responder automaticamente conforme o modo especificado |
| [x weixin --cur](/pt-pt/mod/weixin/--cur.md) | Gestão dos valores predefinidos da sessão atual |
| [x weixin --cfg](/pt-pt/mod/weixin/--cfg.md) | Gestão da configuração do WeChat |
