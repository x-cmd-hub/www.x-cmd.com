---
url: /pt-br/mod/weixin/bot.md
---
# x weixin bot

Funcionalidade do bot do WeChat

## Exemplo

Enviar mensagem de texto para o bot do WeChat

```sh
x weixin bot send --text "Hello from WeChat bot"
```

Enviar imagem para o bot do WeChat

```sh
x weixin bot send --image /path/to/image.jpg
```

Enviar arquivo para o bot do WeChat

```sh
x weixin bot send --file /path/to/file.pdf
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x weixin bot send](#x-weixin-bot-send) | Enviar mensagens para o bot do WeChat |
| [x weixin bot service](#x-weixin-bot-service) | Gerenciar o serviço Gateway |
| [x weixin bot data](#x-weixin-bot-data) | Obter os registros de conversa do bot do WeChat |


### x weixin bot send

Enviar mensagens para o bot do WeChat


- **Exemplo**:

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

- **Uso**:

```sh
x weixin bot send
```

### x weixin bot service

Gerenciar o serviço Gateway


- **Exemplo**:

Exemplo: iniciar a escuta de mensagens

```sh
x weixin service start
```

Exemplo: parar o serviço Gateway

```sh
x weixin service stop
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x weixin bot service start](#x-weixin-bot-service-start) | Iniciar o serviço Gateway |
| [x weixin bot service stop](#x-weixin-bot-service-stop) | Parar o serviço Gateway |
| [x weixin bot service restart](#x-weixin-bot-service-restart) | Reiniciar o serviço Gateway |
| [x weixin bot service status](#x-weixin-bot-service-status) | Mostrar o status do serviço Gateway e sondar o Gateway |
| [x weixin bot service log](#x-weixin-bot-service-log) | Mostrar o log do serviço Gateway |


### x weixin bot service start

Iniciar o serviço Gateway


- **Uso**:

```sh
x weixin bot service start
```

### x weixin bot service stop

Parar o serviço Gateway


- **Uso**:

```sh
x weixin bot service stop
```

### x weixin bot service restart

Reiniciar o serviço Gateway


- **Uso**:

```sh
x weixin bot service restart
```

### x weixin bot service status

Mostrar o status do serviço Gateway e sondar o Gateway


- **Uso**:

```sh
x weixin bot service status
```

### x weixin bot service log

Mostrar o log do serviço Gateway


- **Uso**:

```sh
x weixin bot service log
```

### x weixin bot data

Obter os registros de conversa do bot do WeChat


- **Exemplo**:

Mostrar o caminho do arquivo de dados

```sh
x weixin bot data which
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x weixin bot data which](#x-weixin-bot-data-which) | Mostrar o caminho do arquivo de dados |


### x weixin bot data which

Mostrar o caminho do arquivo de dados


- **Uso**:

```sh
x weixin bot data which
```