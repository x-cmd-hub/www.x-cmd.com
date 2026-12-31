---
url: /pt-br/mod/qywx/abot.md
---
# x qywx abot

Enviar mensagens e gerenciar o serviço de escuta usando o bot inteligente do WXwork

## Exemplo

Enviar mensagens de texto usando o bot inteligente

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

Iniciar o serviço de escuta do bot inteligente

```sh
x qywx abot service start
```

Mostrar o caminho do arquivo de dados do chat especificado

```sh
x qywx abot data which <chat_id>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x qywx abot send](#x-qywx-abot-send) | Enviar mensagens usando o bot inteligente do WXwork |
| [x qywx abot service](#x-qywx-abot-service) | Gerenciar o serviço de escuta do bot inteligente |
| [x qywx abot data](#x-qywx-abot-data) | Gerenciar os arquivos de dados do bot inteligente |


### x qywx abot send

Enviar mensagens usando o bot inteligente do WXwork


- **Exemplo**:

Enviar uma mensagem de texto para o chat especificado

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

Enviar uma mensagem de imagem para o chat especificado

```sh
x qywx abot send --image --chatid <chat_id> /path/to/image.png
```

Enviar um arquivo para o chat especificado

```sh
x qywx abot send --file --chatid <chat_id> /path/to/file.pdf
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x qywx abot send --text](#x-qywx-abot-send-text) | Enviar mensagens de texto |
| [x qywx abot send --image](#x-qywx-abot-send-image) | Enviar mensagens de imagem |
| [x qywx abot send --file](#x-qywx-abot-send-file) | Enviar arquivos |


### x qywx abot send --text

Enviar mensagens de texto


- **Uso**:

```sh
x qywx abot send --text [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | ID do chat |
| `--chat_type` 0&#124;1&#124;2 | Tipo de chat. 1: privado; 2: grupo; 0 ou vazio: compatível |


### x qywx abot send --image

Enviar mensagens de imagem


- **Uso**:

```sh
x qywx abot send --image [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | ID do chat |
| `--chat_type` 0&#124;1&#124;2 | Tipo de chat. 1: privado; 2: grupo; 0 ou vazio: compatível |


### x qywx abot send --file

Enviar arquivos


- **Uso**:

```sh
x qywx abot send --file [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | ID do chat |
| `--chat_type` 0&#124;1&#124;2 | Tipo de chat. 1: privado; 2: grupo; 0 ou vazio: compatível |


### x qywx abot service

Gerenciar o serviço de escuta do bot inteligente


- **Exemplo**:

Iniciar o serviço de escuta

```sh
x qywx abot service start
```

Parar o serviço de escuta

```sh
x qywx abot service stop
```

Verificar o status do serviço

```sh
x qywx abot service status
```

Ver os logs do serviço

```sh
x qywx abot service log <chat_id>
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x qywx abot service start](#x-qywx-abot-service-start) | Iniciar o serviço de escuta do bot inteligente |
| [x qywx abot service stop](#x-qywx-abot-service-stop) | Parar o serviço de escuta do bot inteligente |
| [x qywx abot service restart](#x-qywx-abot-service-restart) | Reiniciar o serviço de escuta do bot inteligente |
| [x qywx abot service status](#x-qywx-abot-service-status) | Mostrar o status do serviço de escuta do bot inteligente |
| [x qywx abot service log](#x-qywx-abot-service-log) | Mostrar os logs do serviço de escuta do bot inteligente |


### x qywx abot service start

Iniciar o serviço de escuta do bot inteligente


- **Uso**:

```sh
x qywx abot service start
```

### x qywx abot service stop

Parar o serviço de escuta do bot inteligente


- **Uso**:

```sh
x qywx abot service stop
```

### x qywx abot service restart

Reiniciar o serviço de escuta do bot inteligente


- **Uso**:

```sh
x qywx abot service restart
```

### x qywx abot service status

Mostrar o status do serviço de escuta do bot inteligente


- **Uso**:

```sh
x qywx abot service status
```

### x qywx abot service log

Mostrar os logs do serviço de escuta do bot inteligente


- **Uso**:

```sh
x qywx abot service log
```

### x qywx abot data

Gerenciar os arquivos de dados do bot inteligente


- **Exemplo**:

Mostrar o caminho do arquivo de dados do chat especificado

```sh
x qywx abot data which <chat_id>
```

- **Uso**:

```sh
x qywx abot data
```