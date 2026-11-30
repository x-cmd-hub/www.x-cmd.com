---
url: /mod/weixin/bot.md
---
# x weixin bot

WeChat bot functionality

## Examples

Send text message to WeChat bot

```sh
x weixin bot send --text "Hello from WeChat bot"
```

Send image to WeChat bot

```sh
x weixin bot send --image /path/to/image.jpg
```

Send file to WeChat bot

```sh
x weixin bot send --file /path/to/file.pdf
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x weixin bot send](#x-weixin-bot-send) | Send messages to WeChat Bot |
| [x weixin bot service](#x-weixin-bot-service) | Manage Gateway Service |
| [x weixin bot data](#x-weixin-bot-data) | Get WeChat bot chat data records |


### x weixin bot send

Send messages to WeChat Bot


- **Examples**:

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

- **Usage**:

```sh
x weixin bot send
```

### x weixin bot service

Manage Gateway Service


- **Examples**:

Example: Start the message listener

```sh
x weixin service start
```

Example: Stop the Gateway service

```sh
x weixin service stop
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x weixin bot service start](#x-weixin-bot-service-start) | Start Gateway service |
| [x weixin bot service stop](#x-weixin-bot-service-stop) | Stop Gateway service |
| [x weixin bot service restart](#x-weixin-bot-service-restart) | Restart Gateway service |
| [x weixin bot service status](#x-weixin-bot-service-status) | Show gateway service status + probe the Gateway |
| [x weixin bot service log](#x-weixin-bot-service-log) | Show gateway service log |


### x weixin bot service start

Start Gateway service


- **Usage**:

```sh
x weixin bot service start
```

### x weixin bot service stop

Stop Gateway service


- **Usage**:

```sh
x weixin bot service stop
```

### x weixin bot service restart

Restart Gateway service


- **Usage**:

```sh
x weixin bot service restart
```

### x weixin bot service status

Show gateway service status + probe the Gateway


- **Usage**:

```sh
x weixin bot service status
```

### x weixin bot service log

Show gateway service log


- **Usage**:

```sh
x weixin bot service log
```

### x weixin bot data

Get WeChat bot chat data records


- **Examples**:

Show data file path

```sh
x weixin bot data which
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x weixin bot data which](#x-weixin-bot-data-which) | Show data file path |


### x weixin bot data which

Show data file path


- **Usage**:

```sh
x weixin bot data which
```