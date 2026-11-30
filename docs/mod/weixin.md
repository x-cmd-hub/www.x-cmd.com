---
url: /mod/weixin.md
---
# x weixin

Use x weixin to send messages to WeChat clawbot. First use requires QR code login configuration.


::: tip
- Interactive env use `x weixin login` to login via QR code. The credentials will be saved locally.
- Run `x weixin --cfg bot_token=<bot_token>` to set bot token directly.
:::


## Examples

Login to WeChat bot via QR code

```sh
x weixin login
```

Start listening for messages

```sh
x weixin listen poll
```

Send text message to WeChat bot

```sh
x weixin send --text "Hello from WeChat bot"
```

Send image to WeChat bot

```sh
x weixin send --image /path/to/image.jpg
```

Send file to WeChat bot

```sh
x weixin send --file /path/to/file.pdf
```

Start interactive REPL mode, executing messages as commands and returning output

```sh
x weixin react --runner repl
```

Parse latest 10 message records (including media download & decryption)

```sh
x weixin parse 1:10
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x weixin bot](/mod/weixin/bot.md) | WeChat bot functionality |
| [x weixin send](/mod/weixin/send.md) | Send messages to WeChat Bot (shortcut for 'x weixin bot send') |
| [x weixin login](/mod/weixin/login.md) | Login to WeChat bot via QR code |
| [x weixin listen](/mod/weixin/listen.md) | Long-poll for WeChat messages |
| [x weixin parse](/mod/weixin/parse.md) | Parse WeChat messages, automatically download and decrypt media files |
| [x weixin react](/mod/weixin/react.md) | Listen for WeChat messages and reply automatically based on the specified mode |
| [x weixin --cur](/mod/weixin/--cur.md) | Current session default value management |
| [x weixin --cfg](/mod/weixin/--cfg.md) | WeChat configuration management |
