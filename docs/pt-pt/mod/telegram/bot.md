---
url: /pt-pt/mod/telegram/bot.md
---
# x telegram bot

Enviar mensagens usando um bot de grupo do Telegram

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x telegram bot send](#x-telegram-bot-send) | Enviar mensagens usando um bot de grupo do Telegram |
| [x telegram bot service](#x-telegram-bot-service) | Gerir o serviço de gateway |
| [x telegram bot data](#x-telegram-bot-data) | Gerir os ficheiros de dados do bot do Telegram |


### x telegram bot send

Enviar mensagens usando um bot de grupo do Telegram


- **Exemplos**:

Enviar mensagens de texto para o grupo do Telegram

```sh
x telegram bot send --text "x-cmd v1.0 released successfully"
```

Enviar mensagens de texto para o canal do Telegram

```sh
x telegram bot send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

Enviar mensagem de texto e guardá-la no ficheiro de dados

```sh
x telegram bot send --text --chatid "-967810017" --fp "x-cmd v1.0 released successfully"
```

Enviar imagens a.png para o grupo do Telegram

```sh
x telegram bot send --image --chatid "-967810017" --file_path ./a.png
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x telegram bot send --text](#x-telegram-bot-send-text) | Enviar uma mensagem de texto |
| [x telegram bot send --raw](#x-telegram-bot-send-raw) | Enviar JSON em bruto |
| [x telegram bot send --contact](#x-telegram-bot-send-contact) | Enviar contacto telefónico |
| [x telegram bot send --dice](#x-telegram-bot-send-dice) | Enviar um emoji animado que mostra valores aleatórios |
| [x telegram bot send --location](#x-telegram-bot-send-location) | Enviar localização |
| [x telegram bot send --venue](#x-telegram-bot-send-venue) | Enviar um local no mapa com uma descrição do lugar |
| [x telegram bot send --poll](#x-telegram-bot-send-poll) | Enviar uma mensagem de enquete |
| [x telegram bot send --stop_poll](#x-telegram-bot-send-stop-poll) | Parar uma enquete |
| [x telegram bot send --image](#x-telegram-bot-send-image) | Enviar uma mensagem de imagem |
| [x telegram bot send --file](#x-telegram-bot-send-file) | Enviar uma mensagem de ficheiro geral |
| [x telegram bot send --video_note](#x-telegram-bot-send-video-note) | Enviar uma mensagem de nota de vídeo |
| [x telegram bot send --video](#x-telegram-bot-send-video) | Enviar uma mensagem de vídeo |
| [x telegram bot send --audio](#x-telegram-bot-send-audio) | Enviar uma mensagem de áudio |
| [x telegram bot send --voice](#x-telegram-bot-send-voice) | Enviar uma mensagem de voz |
| [x telegram bot send --animation](#x-telegram-bot-send-animation) | Enviar uma mensagem de animação (GIF ou vídeo H.264/MPEG-4 AVC sem som) |


### x telegram bot send --text

Enviar uma mensagem de texto


- **Exemplos**:

Enviar mensagens de texto para o grupo do Telegram

```sh
x telegram bot send --text "x-cmd v1.0 released successfully"
```

Enviar mensagens de texto para o grupo do Telegram

```sh
x telegram bot send --text --chatid "-967810017" "x-cmd v1.0 released successfully"
```

Enviar mensagens de texto para o canal do Telegram

```sh
x telegram bot send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

Enviar mensagem de texto e guardá-la no ficheiro de dados

```sh
x telegram bot send --text --chatid "-967810017" --fp "x-cmd v1.0 released successfully"
```

- **Utilização**:

```sh
x telegram bot send --text [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Conteúdo da mensagem em texto Markdown |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--chatid` | Identificador único do chat de destino ou nome de utilizador do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--pipe`, `-p` | Especifica para obter o conteúdo do pipe |
| `--fp` | Registar o conteúdo da mensagem enviada no ficheiro de dados |


### x telegram bot send --raw

Enviar JSON em bruto


- **Exemplos**:

Enviar mensagens de texto para o grupo do Telegram

```sh
x telegram bot send raw - <<A
  {
      "chat_id": "-790401234",
      "text": "hello"
  }
  A
```

- **Utilização**:

```sh
x telegram bot send --raw [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O conteúdo original da mensagem JSON enviada. Podes ler dados JSON da entrada padrão usando \"-\" |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--msg_type` | Fornecer o tipo de mensagem |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |


### x telegram bot send --contact

Enviar contacto telefónico


- **Exemplos**:

Enviar contacto telefónico para o grupo do Telegram

```sh
x telegram bot send --contact --chatid "-967810017" --phone_number "123456789" --first_name "x-cmd"
```

- **Utilização**:

```sh
x telegram bot send --contact [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--phone_number` | Número de telefone do contacto |
| `--first_name` | Nome do contacto |
| `--chatid` | Identificador único do chat de destino ou nome de utilizador do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Registar o conteúdo da mensagem enviada no ficheiro de dados |


### x telegram bot send --dice

Enviar um emoji animado que mostra valores aleatórios


- **Exemplos**:

Enviar um emoji animado que mostra valores aleatórios

```sh
x telegram bot send --dice --chatid "-967810017"
```

- **Utilização**:

```sh
x telegram bot send --dice [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--chatid` | Identificador único do chat de destino ou nome de utilizador do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Registar o conteúdo da mensagem enviada no ficheiro de dados |


### x telegram bot send --location

Enviar localização


- **Exemplos**:

Enviar para o grupo do Telegram um local no mapa com latitude 52 e longitude 53

```sh
x telegram bot send --location --chatid "-967810017" --latitude "52" --longitude "53"
```

- **Utilização**:

```sh
x telegram bot send --location [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--latitude` | Latitude do local |
| `--longitude` | Longitude do local |
| `--chatid` | Identificador único do chat de destino ou nome de utilizador do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Registar o conteúdo da mensagem enviada no ficheiro de dados |


### x telegram bot send --venue

Enviar um local no mapa com uma descrição do lugar


- **Exemplos**:

Enviar para o grupo do Telegram um local com descrição do lugar

```sh
x telegram bot send --venue --chatid "-967810017" --title "Starbucks" --address "123 Main Street" --latitude "52" --longitude "53"
```

- **Utilização**:

```sh
x telegram bot send --venue [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--title` | Nome do local |
| `--address` | Endereço do local |
| `--latitude` | Latitude do local |
| `--longitude` | Longitude do local |
| `--chatid` | Identificador único do chat de destino ou nome de utilizador do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Registar o conteúdo da mensagem enviada no ficheiro de dados |


### x telegram bot send --poll

Enviar uma mensagem de enquete


- **Exemplos**:

Enviar uma enquete para um grupo do Telegram

```sh
x telegram bot send --poll --chatid "-967810017" --question "A Test" --options test1,test2
```

- **Utilização**:

```sh
x telegram bot send --poll [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--question` | Pergunta da enquete, de 1 a 300 caracteres |
| `--options` | Uma lista de 2 a 10 opções de resposta |
| `--chatid` | Identificador único do chat de destino ou nome de utilizador do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Registar o conteúdo da mensagem enviada no ficheiro de dados |


### x telegram bot send --stop_poll

Parar uma enquete


- **Utilização**:

```sh
x telegram bot send --stop_poll [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--message_id` | Identificador da mensagem original com a enquete |
| `--chatid` | Identificador único do chat de destino ou nome de utilizador do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Registar o conteúdo da mensagem enviada no ficheiro de dados |


### x telegram bot send --image

Enviar uma mensagem de imagem


- **Exemplos**:

Enviar imagens a.png para o grupo do Telegram

```sh
x telegram bot send --image --chatid "-967810017" --file_path ./a.png
```

Enviar a imagem e guardá-la no ficheiro de dados

```sh
x telegram bot send --image --chatid "-967810017" --fp --file_path ./a.png
```

- **Utilização**:

```sh
x telegram bot send --image [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--file_path` | Caminho do ficheiro |
| `--chatid` | Identificador único do chat de destino ou nome de utilizador do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Guardar uma cópia local do ficheiro e registar o caminho no ficheiro de dados |


### x telegram bot send --file

Enviar uma mensagem de ficheiro geral


- **Exemplos**:

Enviar o ficheiro a.txt para o grupo do Telegram

```sh
x telegram bot send --file --chatid "-967810017" --file_path ./a.txt
```

Enviar o ficheiro e guardá-lo no ficheiro de dados

```sh
x telegram bot send --file --chatid "-967810017" --fp --file_path ./a.txt
```

- **Utilização**:

```sh
x telegram bot send --file [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--file_path` | Caminho do ficheiro |
| `--chatid` | Identificador único do chat de destino ou nome de utilizador do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Guardar uma cópia local do ficheiro e registar o caminho no ficheiro de dados |


### x telegram bot send --video_note

Enviar uma mensagem de nota de vídeo


- **Exemplos**:

Enviar a nota de vídeo a.mp4 para o grupo do Telegram

```sh
x telegram bot send --video_note --chatid "-967810017" --file_path ./a.mp4
```

Enviar a nota de vídeo e guardá-la no ficheiro de dados

```sh
x telegram bot send --video_note --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Utilização**:

```sh
x telegram bot send --video_note [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--file_path` | Caminho do ficheiro |
| `--chatid` | Identificador único do chat de destino ou nome de utilizador do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Guardar uma cópia local do ficheiro e registar o caminho no ficheiro de dados |


### x telegram bot send --video

Enviar uma mensagem de vídeo


- **Exemplos**:

Enviar o vídeo a.mp4 para o grupo do Telegram

```sh
x telegram bot send --video --chatid "-967810017" --file_path ./a.mp4
```

Enviar o vídeo e guardá-lo no ficheiro de dados

```sh
x telegram bot send --video --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Utilização**:

```sh
x telegram bot send --video [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--file_path` | Caminho do ficheiro |
| `--chatid` | Identificador único do chat de destino ou nome de utilizador do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Guardar uma cópia local do ficheiro e registar o caminho no ficheiro de dados |


### x telegram bot send --audio

Enviar uma mensagem de áudio


- **Exemplos**:

Enviar o áudio a.mp4 para o grupo do Telegram

```sh
x telegram bot send --audio --chatid "-967810017" --file_path ./a.mp4
```

Enviar o áudio e guardá-lo no ficheiro de dados

```sh
x telegram bot send --audio --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Utilização**:

```sh
x telegram bot send --audio [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--file_path` | Caminho do ficheiro |
| `--chatid` | Identificador único do chat de destino ou nome de utilizador do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Guardar uma cópia local do ficheiro e registar o caminho no ficheiro de dados |


### x telegram bot send --voice

Enviar uma mensagem de voz


- **Exemplos**:

Enviar a mensagem de voz a.mp4 para o grupo do Telegram

```sh
x telegram bot send voice --chatid "-967810017" --file_path ./a.mp4
```

Enviar a mensagem de voz e guardá-la no ficheiro de dados

```sh
x telegram bot send --voice --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Utilização**:

```sh
x telegram bot send --voice [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--file_path` | Caminho do ficheiro |
| `--chatid` | Identificador único do chat de destino ou nome de utilizador do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Guardar uma cópia local do ficheiro e registar o caminho no ficheiro de dados |


### x telegram bot send --animation

Enviar uma mensagem de animação (GIF ou vídeo H.264/MPEG-4 AVC sem som)


- **Exemplos**:

Enviar o ficheiro de animação a.gif para o grupo do Telegram

```sh
x telegram bot send --animation --chatid "-967810017" --file_path ./a.gif
```

Enviar a animação e guardá-la no ficheiro de dados

```sh
x telegram bot send --animation --chatid "-967810017" --fp --file_path ./a.gif
```

- **Utilização**:

```sh
x telegram bot send --animation [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--file_path` | Caminho do ficheiro |
| `--chatid` | Identificador único do chat de destino ou nome de utilizador do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Guardar uma cópia local do ficheiro e registar o caminho no ficheiro de dados |


### x telegram bot service

Gerir o serviço de gateway


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x telegram bot service start](#x-telegram-bot-service-start) | Iniciar o serviço de gateway |
| [x telegram bot service stop](#x-telegram-bot-service-stop) | Parar o serviço de gateway |
| [x telegram bot service status](#x-telegram-bot-service-status) | Mostrar o estado do serviço de gateway + testar o gateway |
| [x telegram bot service log](#x-telegram-bot-service-log) | Mostrar o log do serviço de gateway |


### x telegram bot service start

Iniciar o serviço de gateway


- **Utilização**:

```sh
x telegram bot service start
```

### x telegram bot service stop

Parar o serviço de gateway


- **Utilização**:

```sh
x telegram bot service stop
```

### x telegram bot service status

Mostrar o estado do serviço de gateway + testar o gateway


- **Utilização**:

```sh
x telegram bot service status
```

### x telegram bot service log

Mostrar o log do serviço de gateway


- **Utilização**:

```sh
x telegram bot service log
```

### x telegram bot data

Gerir os ficheiros de dados do bot do Telegram


- **Exemplos**:

Mostrar o caminho do ficheiro de dados do chat especificado

```sh
x telegram bot data which <chat_id>
```

Mostrar os registos de mensagens enviadas

```sh
x telegram bot data get <chat_id>
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x telegram bot data get](#x-telegram-bot-data-get) | Mostrar os registos de mensagens enviadas |


### x telegram bot data get

Mostrar os registos de mensagens enviadas


- **Exemplos**:

Mostrar os registos de mensagens enviadas do chat especificado

```sh
x telegram bot data get <chat_id>
```

- **Utilização**:

```sh
x telegram bot data get <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do chat |
