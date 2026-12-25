---
url: /pt-pt/mod/qywx/abot.md
---
# x qywx abot

Enviar mensagens e gerir o serviço de escuta usando o bot inteligente do WXwork

## Exemplos

Enviar mensagens de texto usando o bot inteligente

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

Iniciar o serviço de escuta do bot inteligente

```sh
x qywx abot service start
```

Mostrar o caminho do ficheiro de dados do chat especificado

```sh
x qywx abot data which <chat_id>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x qywx abot send](#x-qywx-abot-send) | Enviar mensagens usando o bot inteligente do WXwork |
| [x qywx abot service](#x-qywx-abot-service) | Gerir o serviço de escuta do bot inteligente |
| [x qywx abot data](#x-qywx-abot-data) | Gerir os ficheiros de dados do bot inteligente |


### x qywx abot send

Enviar mensagens usando o bot inteligente do WXwork


- **Exemplos**:

Enviar uma mensagem de texto para a conversa especificada

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

Enviar uma mensagem de imagem para a conversa especificada

```sh
x qywx abot send --image --chatid <chat_id> /path/to/image.png
```

Enviar um ficheiro para a conversa especificada

```sh
x qywx abot send --file --chatid <chat_id> /path/to/file.pdf
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x qywx abot send --text](#x-qywx-abot-send-text) | Enviar mensagens de texto |
| [x qywx abot send --image](#x-qywx-abot-send-image) | Enviar mensagens de imagem |
| [x qywx abot send --file](#x-qywx-abot-send-file) | Enviar ficheiros |


### x qywx abot send --text

Enviar mensagens de texto


- **Utilização**:

```sh
x qywx abot send --text [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | ID do chat |
| `--chat_type` 0&#124;1&#124;2 | Tipo de chat. 1: privado; 2: grupo; 0 ou vazio: compatível |


### x qywx abot send --image

Enviar mensagens de imagem


- **Utilização**:

```sh
x qywx abot send --image [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | ID do chat |
| `--chat_type` 0&#124;1&#124;2 | Tipo de chat. 1: privado; 2: grupo; 0 ou vazio: compatível |


### x qywx abot send --file

Enviar ficheiros


- **Utilização**:

```sh
x qywx abot send --file [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | ID do chat |
| `--chat_type` 0&#124;1&#124;2 | Tipo de chat. 1: privado; 2: grupo; 0 ou vazio: compatível |


### x qywx abot service

Gerir o serviço de escuta do bot inteligente


- **Exemplos**:

Iniciar o serviço de escuta

```sh
x qywx abot service start
```

Parar o serviço de escuta

```sh
x qywx abot service stop
```

Verificar o estado do serviço

```sh
x qywx abot service status
```

Ver os logs do serviço

```sh
x qywx abot service log <chat_id>
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x qywx abot service start](#x-qywx-abot-service-start) | Iniciar o serviço de escuta do bot inteligente |
| [x qywx abot service stop](#x-qywx-abot-service-stop) | Parar o serviço de escuta do bot inteligente |
| [x qywx abot service restart](#x-qywx-abot-service-restart) | Reiniciar o serviço de escuta do bot inteligente |
| [x qywx abot service status](#x-qywx-abot-service-status) | Mostrar o estado do serviço de escuta do bot inteligente |
| [x qywx abot service log](#x-qywx-abot-service-log) | Mostrar os logs do serviço de escuta do bot inteligente |


### x qywx abot service start

Iniciar o serviço de escuta do bot inteligente


- **Utilização**:

```sh
x qywx abot service start
```

### x qywx abot service stop

Parar o serviço de escuta do bot inteligente


- **Utilização**:

```sh
x qywx abot service stop
```

### x qywx abot service restart

Reiniciar o serviço de escuta do bot inteligente


- **Utilização**:

```sh
x qywx abot service restart
```

### x qywx abot service status

Mostrar o estado do serviço de escuta do bot inteligente


- **Utilização**:

```sh
x qywx abot service status
```

### x qywx abot service log

Mostrar os logs do serviço de escuta do bot inteligente


- **Utilização**:

```sh
x qywx abot service log
```

### x qywx abot data

Gerir os ficheiros de dados do bot inteligente


- **Exemplos**:

Mostrar o caminho do ficheiro de dados do chat especificado

```sh
x qywx abot data which <chat_id>
```

- **Utilização**:

```sh
x qywx abot data
```