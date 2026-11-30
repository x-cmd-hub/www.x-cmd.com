---
url: /es/mod/telegram/send.md
---
# x telegram send

Enviar mensajes usando un bot de grupo de Telegram (equivalente a `x telegram bot send`)

## Ejemplos

Enviar mensajes de texto al grupo de Telegram

```sh
x telegram send --text "x-cmd v1.0 released successfully"
```

Enviar mensajes de texto al canal de Telegram

```sh
x telegram send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

Enviar mensaje de texto y guardarlo en el archivo de datos

```sh
x telegram send --text --chatid "-967810017" --fp "x-cmd v1.0 released successfully"
```

Enviar imágenes a.png al grupo de Telegram

```sh
x telegram send --image --chatid "-967810017" --file_path ./a.png
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x telegram send --text](#x-telegram-send-text) | Enviar un mensaje de texto |
| [x telegram send --raw](#x-telegram-send-raw) | Enviar JSON sin procesar |
| [x telegram send --contact](#x-telegram-send-contact) | Enviar contacto telefónico |
| [x telegram send --dice](#x-telegram-send-dice) | Enviar un emoji animado que muestra valores aleatorios |
| [x telegram send --location](#x-telegram-send-location) | Enviar ubicación |
| [x telegram send --venue](#x-telegram-send-venue) | Enviar una ubicación en el mapa con una descripción del lugar |
| [x telegram send --poll](#x-telegram-send-poll) | Enviar un mensaje de encuesta |
| [x telegram send --stop_poll](#x-telegram-send-stop-poll) | Detener una encuesta |
| [x telegram send --image](#x-telegram-send-image) | Enviar un mensaje de imagen |
| [x telegram send --file](#x-telegram-send-file) | Enviar un mensaje de archivo general |
| [x telegram send --video_note](#x-telegram-send-video-note) | Enviar un mensaje de nota de vídeo |
| [x telegram send --video](#x-telegram-send-video) | Enviar un mensaje de vídeo |
| [x telegram send --audio](#x-telegram-send-audio) | Enviar un mensaje de audio |
| [x telegram send --voice](#x-telegram-send-voice) | Enviar un mensaje de voz |
| [x telegram send --animation](#x-telegram-send-animation) | Enviar un mensaje de animación (GIF o vídeo H.264/MPEG-4 AVC sin sonido) |


### x telegram send --text

Enviar un mensaje de texto


- **Ejemplos**:

Enviar mensajes de texto al grupo de Telegram

```sh
x telegram send --text "x-cmd v1.0 released successfully"
```

Enviar mensajes de texto al grupo de Telegram

```sh
x telegram send --text --chatid "-967810017" "x-cmd v1.0 released successfully"
```

Enviar mensajes de texto al canal de Telegram

```sh
x telegram send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

Enviar mensaje de texto y guardarlo en el archivo de datos

```sh
x telegram send --text --chatid "-967810017" --fp "x-cmd v1.0 released successfully"
```

- **Uso**:

```sh
x telegram send --text [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Contenido del mensaje en texto Markdown |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--chatid` | Identificador único del chat de destino o nombre de usuario del canal de destino (en el formato @channelusername) |
| `--pipe`, `-p` | Especificar para obtener el contenido de la tubería |
| `--token` | El token que usan los bots de grupo especificados para enviar mensajes |
| `--fp` | Registrar el contenido del mensaje enviado en el archivo de datos |


### x telegram send --raw

Enviar JSON sin procesar


- **Ejemplos**:

Enviar mensajes de texto al grupo de Telegram

```sh
x telegram send raw - <<A
  {
      "chat_id": "-790401234",
      "text": "hello"
  }
  A
```

- **Uso**:

```sh
x telegram send --raw [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El contenido original del mensaje JSON que se envió. Puede leer datos JSON desde la entrada estándar usando "-" |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--msg_type` | Proporcionar el tipo de mensaje |
| `--token` | El token que usan los bots de grupo especificados para enviar mensajes |


### x telegram send --contact

Enviar contacto telefónico


- **Ejemplos**:

Enviar contacto telefónico al grupo de Telegram

```sh
x telegram send --contact --chatid "-967810017" --phone_number "123456789" --first_name "x-cmd"
```

- **Uso**:

```sh
x telegram send --contact [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--phone_number` | Número de teléfono del contacto |
| `--first_name` | Nombre del contacto |
| `--chatid` | Identificador único del chat de destino o nombre de usuario del canal de destino (en el formato @channelusername) |
| `--token` | El token que usan los bots de grupo especificados para enviar mensajes |
| `--fp` | Registrar el contenido del mensaje enviado en el archivo de datos |


### x telegram send --dice

Enviar un emoji animado que muestra valores aleatorios


- **Ejemplos**:

Enviar un emoji animado que muestra valores aleatorios

```sh
x telegram send --dice --chatid "-967810017"
```

- **Uso**:

```sh
x telegram send --dice [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--chatid` | Identificador único del chat de destino o nombre de usuario del canal de destino (en el formato @channelusername) |
| `--token` | El token que usan los bots de grupo especificados para enviar mensajes |


### x telegram send --location

Enviar ubicación


- **Ejemplos**:

Enviar una ubicación en el mapa con latitud 52 y longitud 53 al grupo de Telegram

```sh
x telegram send --location --chatid "-967810017" --latitude "52" --longitude "53"
```

- **Uso**:

```sh
x telegram send --location [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--latitude` | Latitud de la ubicación |
| `--longitude` | Longitud de la ubicación |
| `--chatid` | Identificador único del chat de destino o nombre de usuario del canal de destino (en el formato @channelusername) |
| `--token` | El token que usan los bots de grupo especificados para enviar mensajes |
| `--fp` | Registrar el contenido del mensaje enviado en el archivo de datos |


### x telegram send --venue

Enviar una ubicación en el mapa con una descripción del lugar


- **Ejemplos**:

Enviar ubicación con descripción del lugar al grupo de Telegram

```sh
x telegram send --venue --chatid "-967810017" --title "Starbucks" --address "123 Main Street" --latitude "52" --longitude "53"
```

- **Uso**:

```sh
x telegram send --venue [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--title` | Nombre del lugar |
| `--address` | Dirección del lugar |
| `--latitude` | Latitud de la ubicación |
| `--longitude` | Longitud de la ubicación |
| `--chatid` | Identificador único del chat de destino o nombre de usuario del canal de destino (en el formato @channelusername) |
| `--token` | El token que usan los bots de grupo especificados para enviar mensajes |


### x telegram send --poll

Enviar un mensaje de encuesta


- **Ejemplos**:

Enviar una encuesta a un grupo de Telegram

```sh
x telegram send --poll --chatid "-967810017" --question "A Test" --options test1,test2
```

- **Uso**:

```sh
x telegram send --poll [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--question` | Pregunta de la encuesta, de 1 a 300 caracteres |
| `--options` | Una lista de 2 a 10 opciones de respuesta |
| `--chatid` | Identificador único del chat de destino o nombre de usuario del canal de destino (en el formato @channelusername) |
| `--token` | El token que usan los bots de grupo especificados para enviar mensajes |
| `--fp` | Registrar el contenido del mensaje enviado en el archivo de datos |


### x telegram send --stop_poll

Detener una encuesta


- **Uso**:

```sh
x telegram send --stop_poll [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--message_id` | Identificador del mensaje original con la encuesta |
| `--chatid` | Identificador único del chat de destino o nombre de usuario del canal de destino (en el formato @channelusername) |
| `--token` | El token que usan los bots de grupo especificados para enviar mensajes |


### x telegram send --image

Enviar un mensaje de imagen


- **Ejemplos**:

Enviar imágenes a.png al grupo de Telegram

```sh
x telegram send --image --chatid "-967810017" --file_path ./a.png
```

- **Uso**:

```sh
x telegram send --image [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--file_path` | Ruta del archivo |
| `--chatid` | Identificador único del chat de destino o nombre de usuario del canal de destino (en el formato @channelusername) |
| `--token` | El token que usan los bots de grupo especificados para enviar mensajes |
| `--fp` | Guardar una copia local del archivo y registrar su ruta en el archivo de datos |


### x telegram send --file

Enviar un mensaje de archivo general


- **Ejemplos**:

Enviar el archivo a.txt al grupo de Telegram

```sh
x telegram send --file --chatid "-967810017" --file_path ./a.txt
```

Enviar el archivo y guardarlo en el archivo de datos

```sh
x telegram send --file --chatid "-967810017" --fp --file_path ./a.txt
```

- **Uso**:

```sh
x telegram send --file [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--file_path` | Ruta del archivo |
| `--chatid` | Identificador único del chat de destino o nombre de usuario del canal de destino (en el formato @channelusername) |
| `--token` | El token que usan los bots de grupo especificados para enviar mensajes |
| `--fp` | Guardar una copia local del archivo y registrar su ruta en el archivo de datos |


### x telegram send --video_note

Enviar un mensaje de nota de vídeo


- **Ejemplos**:

Enviar la nota de vídeo a.mp4 al grupo de Telegram

```sh
x telegram send --video_note --chatid "-967810017" --file_path ./a.mp4
```

Enviar la nota de vídeo y guardarla en el archivo de datos

```sh
x telegram send --video_note --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Uso**:

```sh
x telegram send --video_note [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--file_path` | Ruta del archivo |
| `--chatid` | Identificador único del chat de destino o nombre de usuario del canal de destino (en el formato @channelusername) |
| `--token` | El token que usan los bots de grupo especificados para enviar mensajes |
| `--fp` | Guardar una copia local del archivo y registrar su ruta en el archivo de datos |


### x telegram send --video

Enviar un mensaje de vídeo


- **Ejemplos**:

Enviar el vídeo a.mp4 al grupo de Telegram

```sh
x telegram send --video --chatid "-967810017" --file_path ./a.mp4
```

Enviar el vídeo y guardarlo en el archivo de datos

```sh
x telegram send --video --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Uso**:

```sh
x telegram send --video [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--file_path` | Ruta del archivo |
| `--chatid` | Identificador único del chat de destino o nombre de usuario del canal de destino (en el formato @channelusername) |
| `--token` | El token que usan los bots de grupo especificados para enviar mensajes |
| `--fp` | Guardar una copia local del archivo y registrar su ruta en el archivo de datos |


### x telegram send --audio

Enviar un mensaje de audio


- **Ejemplos**:

Enviar el audio a.mp4 al grupo de Telegram

```sh
x telegram send --audio --chatid "-967810017" --file_path ./a.mp4
```

Enviar el audio y guardarlo en el archivo de datos

```sh
x telegram send --audio --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Uso**:

```sh
x telegram send --audio [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--file_path` | Ruta del archivo |
| `--chatid` | Identificador único del chat de destino o nombre de usuario del canal de destino (en el formato @channelusername) |
| `--token` | El token que usan los bots de grupo especificados para enviar mensajes |
| `--fp` | Guardar una copia local del archivo y registrar su ruta en el archivo de datos |


### x telegram send --voice

Enviar un mensaje de voz


- **Ejemplos**:

Enviar la nota de voz a.mp4 al grupo de Telegram

```sh
x telegram send voice --chatid "-967810017" --file_path ./a.mp4
```

Enviar la nota de voz y guardarla en el archivo de datos

```sh
x telegram send --voice --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Uso**:

```sh
x telegram send --voice [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--file_path` | Ruta del archivo |
| `--chatid` | Identificador único del chat de destino o nombre de usuario del canal de destino (en el formato @channelusername) |
| `--token` | El token que usan los bots de grupo especificados para enviar mensajes |
| `--fp` | Guardar una copia local del archivo y registrar su ruta en el archivo de datos |


### x telegram send --animation

Enviar un mensaje de animación (GIF o vídeo H.264/MPEG-4 AVC sin sonido)


- **Ejemplos**:

Enviar el archivo de animación a.gif al grupo de Telegram

```sh
x telegram send --animation --chatid "-967810017" --file_path ./a.gif
```

Enviar la animación y guardarla en el archivo de datos

```sh
x telegram send --animation --chatid "-967810017" --fp --file_path ./a.gif
```

- **Uso**:

```sh
x telegram send --animation [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--file_path` | Ruta del archivo |
| `--chatid` | Identificador único del chat de destino o nombre de usuario del canal de destino (en el formato @channelusername) |
| `--token` | El token que usan los bots de grupo especificados para enviar mensajes |
| `--fp` | Guardar una copia local del archivo y registrar su ruta en el archivo de datos |
