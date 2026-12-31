---
url: /pt-br/mod/telegram/bot.md
---
# x telegram bot

Enviar mensagens usando um bot de grupo do Telegram

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x telegram bot send](#x-telegram-bot-send) | Enviar mensagens usando um bot de grupo do Telegram |
| [x telegram bot service](#x-telegram-bot-service) | Gerenciar o serviço de gateway |
| [x telegram bot data](#x-telegram-bot-data) | Gerenciar os arquivos de dados do bot do Telegram |


### x telegram bot send

Enviar mensagens usando um bot de grupo do Telegram


- **Exemplo**:

Enviar mensagens de texto para o grupo do Telegram

```sh
x telegram bot send --text "x-cmd v1.0 released successfully"
```

Enviar mensagens de texto para o canal do Telegram

```sh
x telegram bot send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

Enviar mensagem de texto e salvá-la no arquivo de dados

```sh
x telegram bot send --text --chatid "-967810017" --fp "x-cmd v1.0 released successfully"
```

Enviar imagens a.png para o grupo do Telegram

```sh
x telegram bot send --image --chatid "-967810017" --file_path ./a.png
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x telegram bot send --text](#x-telegram-bot-send-text) | Enviar uma mensagem de texto |
| [x telegram bot send --raw](#x-telegram-bot-send-raw) | Enviar JSON bruto |
| [x telegram bot send --contact](#x-telegram-bot-send-contact) | Enviar contato telefônico |
| [x telegram bot send --dice](#x-telegram-bot-send-dice) | Enviar um emoji animado que exibe valores aleatórios |
| [x telegram bot send --location](#x-telegram-bot-send-location) | Enviar localização |
| [x telegram bot send --venue](#x-telegram-bot-send-venue) | Enviar um local no mapa com uma descrição do lugar |
| [x telegram bot send --poll](#x-telegram-bot-send-poll) | Enviar uma mensagem de enquete |
| [x telegram bot send --stop_poll](#x-telegram-bot-send-stop-poll) | Parar uma enquete |
| [x telegram bot send --image](#x-telegram-bot-send-image) | Enviar uma mensagem de imagem |
| [x telegram bot send --file](#x-telegram-bot-send-file) | Enviar uma mensagem de arquivo geral |
| [x telegram bot send --video_note](#x-telegram-bot-send-video-note) | Enviar uma mensagem de nota de vídeo |
| [x telegram bot send --video](#x-telegram-bot-send-video) | Enviar uma mensagem de vídeo |
| [x telegram bot send --audio](#x-telegram-bot-send-audio) | Enviar uma mensagem de áudio |
| [x telegram bot send --voice](#x-telegram-bot-send-voice) | Enviar uma mensagem de voz |
| [x telegram bot send --animation](#x-telegram-bot-send-animation) | Enviar uma mensagem de animação (GIF ou vídeo H.264/MPEG-4 AVC sem som) |


### x telegram bot send --text

Enviar uma mensagem de texto


- **Exemplo**:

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

Enviar mensagem de texto e salvá-la no arquivo de dados

```sh
x telegram bot send --text --chatid "-967810017" --fp "x-cmd v1.0 released successfully"
```

- **Uso**:

```sh
x telegram bot send --text [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Conteúdo da mensagem em texto Markdown |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--chatid` | Identificador único do chat de destino ou nome de usuário do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--pipe`, `-p` | Especifique para obter o conteúdo do pipe |
| `--fp` | Registrar o conteúdo da mensagem enviada no arquivo de dados |


### x telegram bot send --raw

Enviar JSON bruto


- **Exemplo**:

Enviar mensagens de texto para o grupo do Telegram

```sh
x telegram bot send raw - <<A
  {
      "chat_id": "-790401234",
      "text": "hello"
  }
  A
```

- **Uso**:

```sh
x telegram bot send --raw [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O conteúdo original da mensagem JSON enviada. Você pode ler dados JSON da entrada padrão usando \"-\" |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--msg_type` | Fornecer o tipo de mensagem |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |


### x telegram bot send --contact

Enviar contato telefônico


- **Exemplo**:

Enviar contato telefônico para o grupo do Telegram

```sh
x telegram bot send --contact --chatid "-967810017" --phone_number "123456789" --first_name "x-cmd"
```

- **Uso**:

```sh
x telegram bot send --contact [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--phone_number` | Número de telefone do contato |
| `--first_name` | Nome do contato |
| `--chatid` | Identificador único do chat de destino ou nome de usuário do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Registrar o conteúdo da mensagem enviada no arquivo de dados |


### x telegram bot send --dice

Enviar um emoji animado que exibe valores aleatórios


- **Exemplo**:

Enviar um emoji animado que exibe valores aleatórios

```sh
x telegram bot send --dice --chatid "-967810017"
```

- **Uso**:

```sh
x telegram bot send --dice [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--chatid` | Identificador único do chat de destino ou nome de usuário do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Registrar o conteúdo da mensagem enviada no arquivo de dados |


### x telegram bot send --location

Enviar localização


- **Exemplo**:

Enviar para o grupo do Telegram um local no mapa com latitude 52 e longitude 53

```sh
x telegram bot send --location --chatid "-967810017" --latitude "52" --longitude "53"
```

- **Uso**:

```sh
x telegram bot send --location [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--latitude` | Latitude do local |
| `--longitude` | Longitude do local |
| `--chatid` | Identificador único do chat de destino ou nome de usuário do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Registrar o conteúdo da mensagem enviada no arquivo de dados |


### x telegram bot send --venue

Enviar um local no mapa com uma descrição do lugar


- **Exemplo**:

Enviar para o grupo do Telegram um local com descrição do lugar

```sh
x telegram bot send --venue --chatid "-967810017" --title "Starbucks" --address "123 Main Street" --latitude "52" --longitude "53"
```

- **Uso**:

```sh
x telegram bot send --venue [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--title` | Nome do local |
| `--address` | Endereço do local |
| `--latitude` | Latitude do local |
| `--longitude` | Longitude do local |
| `--chatid` | Identificador único do chat de destino ou nome de usuário do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Registrar o conteúdo da mensagem enviada no arquivo de dados |


### x telegram bot send --poll

Enviar uma mensagem de enquete


- **Exemplo**:

Enviar uma enquete para um grupo do Telegram

```sh
x telegram bot send --poll --chatid "-967810017" --question "A Test" --options test1,test2
```

- **Uso**:

```sh
x telegram bot send --poll [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--question` | Pergunta da enquete, de 1 a 300 caracteres |
| `--options` | Uma lista de 2 a 10 opções de resposta |
| `--chatid` | Identificador único do chat de destino ou nome de usuário do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Registrar o conteúdo da mensagem enviada no arquivo de dados |


### x telegram bot send --stop_poll

Parar uma enquete


- **Uso**:

```sh
x telegram bot send --stop_poll [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--message_id` | Identificador da mensagem original com a enquete |
| `--chatid` | Identificador único do chat de destino ou nome de usuário do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Registrar o conteúdo da mensagem enviada no arquivo de dados |


### x telegram bot send --image

Enviar uma mensagem de imagem


- **Exemplo**:

Enviar imagens a.png para o grupo do Telegram

```sh
x telegram bot send --image --chatid "-967810017" --file_path ./a.png
```

Enviar a imagem e salvá-la no arquivo de dados

```sh
x telegram bot send --image --chatid "-967810017" --fp --file_path ./a.png
```

- **Uso**:

```sh
x telegram bot send --image [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--file_path` | Caminho do arquivo |
| `--chatid` | Identificador único do chat de destino ou nome de usuário do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Salvar uma cópia local do arquivo e registrar o caminho no arquivo de dados |


### x telegram bot send --file

Enviar uma mensagem de arquivo geral


- **Exemplo**:

Enviar o arquivo a.txt para o grupo do Telegram

```sh
x telegram bot send --file --chatid "-967810017" --file_path ./a.txt
```

Enviar o arquivo e salvá-lo no arquivo de dados

```sh
x telegram bot send --file --chatid "-967810017" --fp --file_path ./a.txt
```

- **Uso**:

```sh
x telegram bot send --file [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--file_path` | Caminho do arquivo |
| `--chatid` | Identificador único do chat de destino ou nome de usuário do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Salvar uma cópia local do arquivo e registrar o caminho no arquivo de dados |


### x telegram bot send --video_note

Enviar uma mensagem de nota de vídeo


- **Exemplo**:

Enviar a nota de vídeo a.mp4 para o grupo do Telegram

```sh
x telegram bot send --video_note --chatid "-967810017" --file_path ./a.mp4
```

Enviar a nota de vídeo e salvá-la no arquivo de dados

```sh
x telegram bot send --video_note --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Uso**:

```sh
x telegram bot send --video_note [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--file_path` | Caminho do arquivo |
| `--chatid` | Identificador único do chat de destino ou nome de usuário do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Salvar uma cópia local do arquivo e registrar o caminho no arquivo de dados |


### x telegram bot send --video

Enviar uma mensagem de vídeo


- **Exemplo**:

Enviar o vídeo a.mp4 para o grupo do Telegram

```sh
x telegram bot send --video --chatid "-967810017" --file_path ./a.mp4
```

Enviar o vídeo e salvá-lo no arquivo de dados

```sh
x telegram bot send --video --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Uso**:

```sh
x telegram bot send --video [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--file_path` | Caminho do arquivo |
| `--chatid` | Identificador único do chat de destino ou nome de usuário do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Salvar uma cópia local do arquivo e registrar o caminho no arquivo de dados |


### x telegram bot send --audio

Enviar uma mensagem de áudio


- **Exemplo**:

Enviar o áudio a.mp4 para o grupo do Telegram

```sh
x telegram bot send --audio --chatid "-967810017" --file_path ./a.mp4
```

Enviar o áudio e salvá-lo no arquivo de dados

```sh
x telegram bot send --audio --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Uso**:

```sh
x telegram bot send --audio [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--file_path` | Caminho do arquivo |
| `--chatid` | Identificador único do chat de destino ou nome de usuário do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Salvar uma cópia local do arquivo e registrar o caminho no arquivo de dados |


### x telegram bot send --voice

Enviar uma mensagem de voz


- **Exemplo**:

Enviar a mensagem de voz a.mp4 para o grupo do Telegram

```sh
x telegram bot send voice --chatid "-967810017" --file_path ./a.mp4
```

Enviar a mensagem de voz e salvá-la no arquivo de dados

```sh
x telegram bot send --voice --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Uso**:

```sh
x telegram bot send --voice [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--file_path` | Caminho do arquivo |
| `--chatid` | Identificador único do chat de destino ou nome de usuário do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Salvar uma cópia local do arquivo e registrar o caminho no arquivo de dados |


### x telegram bot send --animation

Enviar uma mensagem de animação (GIF ou vídeo H.264/MPEG-4 AVC sem som)


- **Exemplo**:

Enviar o arquivo de animação a.gif para o grupo do Telegram

```sh
x telegram bot send --animation --chatid "-967810017" --file_path ./a.gif
```

Enviar a animação e salvá-la no arquivo de dados

```sh
x telegram bot send --animation --chatid "-967810017" --fp --file_path ./a.gif
```

- **Uso**:

```sh
x telegram bot send --animation [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--file_path` | Caminho do arquivo |
| `--chatid` | Identificador único do chat de destino ou nome de usuário do canal de destino (no formato @channelusername) |
| `--token` | O token usado pelo grupo de bots especificado para enviar mensagens |
| `--fp` | Salvar uma cópia local do arquivo e registrar o caminho no arquivo de dados |


### x telegram bot service

Gerenciar o serviço de gateway


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x telegram bot service start](#x-telegram-bot-service-start) | Iniciar o serviço de gateway |
| [x telegram bot service stop](#x-telegram-bot-service-stop) | Parar o serviço de gateway |
| [x telegram bot service status](#x-telegram-bot-service-status) | Mostrar o status do serviço de gateway + testar o gateway |
| [x telegram bot service log](#x-telegram-bot-service-log) | Mostrar o log do serviço de gateway |


### x telegram bot service start

Iniciar o serviço de gateway


- **Uso**:

```sh
x telegram bot service start
```

### x telegram bot service stop

Parar o serviço de gateway


- **Uso**:

```sh
x telegram bot service stop
```

### x telegram bot service status

Mostrar o status do serviço de gateway + testar o gateway


- **Uso**:

```sh
x telegram bot service status
```

### x telegram bot service log

Mostrar o log do serviço de gateway


- **Uso**:

```sh
x telegram bot service log
```

### x telegram bot data

Gerenciar os arquivos de dados do bot do Telegram


- **Exemplo**:

Mostrar o caminho do arquivo de dados do chat especificado

```sh
x telegram bot data which <chat_id>
```

Exibir os registros de mensagens enviadas

```sh
x telegram bot data get <chat_id>
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x telegram bot data get](#x-telegram-bot-data-get) | Exibir os registros de mensagens enviadas |


### x telegram bot data get

Exibir os registros de mensagens enviadas


- **Exemplo**:

Exibir os registros de mensagens enviadas do chat especificado

```sh
x telegram bot data get <chat_id>
```

- **Uso**:

```sh
x telegram bot data get <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do chat |
