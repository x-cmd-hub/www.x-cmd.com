---
url: /es/mod/claw/telegram.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> telegram

Herramientas de consulta de mensajes de Telegram

## Ejemplos

Escenario: Enviar un mensaje de texto al chat de Telegram con el chatid mychatid

```sh
x claw telegram send --chatid mychatid --text 'hello'
```

Escenario: Revisar en lote los mensajes de la línea 100-200 para el chatid mychatid

```sh
x claw telegram get-msg mychatid 100:200
```

Escenario: Tras procesar 100 mensajes, actualizar el desplazamiento de lectura para este chatid

```sh
x claw telegram update-offset mychatid 100
```

Escenario: Obtener el número de no leídos del chatid para decidir si lanzar un Agente

```sh
x claw telegram unread-count mychatid
```

Escenario: Lectura condicional: obtener mensajes solo cuando se detectan mensajes no leídos (has-unread usa el código de salida 0/1)

```sh
if x claw telegram has-unread mychatid; then
    x claw telegram recent-msg mychatid
fi

```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x claw telegram get-msg](#x-claw-telegram-get-msg) | Obtener mensajes por rango de líneas |
| [x claw telegram unread-count](#x-claw-telegram-unread-count) | Mostrar el número de mensajes no leídos (imprime el número por stdout) |
| [x claw telegram recent-msg](#x-claw-telegram-recent-msg) | Mostrar todos los mensajes no leídos recientes |
| [x claw telegram has-unread](#x-claw-telegram-has-unread) | Comprobar si hay mensajes no leídos. El código de salida 0 significa sí, 1 significa no. Sin salida por stdout; consume el código de salida con if o &&/&#124;&#124; en los scripts. |
| [x claw telegram send](#x-claw-telegram-send) | Enviar mensajes de texto/imagen/archivo/vídeo |
| [x claw telegram update-offset](#x-claw-telegram-update-offset) | Actualizar el desplazamiento de lectura al número de línea especificado, marcando como leídos los mensajes hasta esa línea |


### x claw telegram get-msg

Obtener mensajes por rango de líneas


- **Uso**:

```sh
x claw telegram get-msg <#1> <#2> <#3>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de chat de Telegram |
| `#2` | Rango de líneas (p. ej. 100:200) o línea inicial |
| `#3` | Número de línea final (opcional, se usa con la línea inicial) |


### x claw telegram unread-count

Mostrar el número de mensajes no leídos (imprime el número por stdout)


- **Uso**:

```sh
x claw telegram unread-count <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de chat de Telegram |


### x claw telegram recent-msg

Mostrar todos los mensajes no leídos recientes


- **Uso**:

```sh
x claw telegram recent-msg <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de chat de Telegram |


### x claw telegram has-unread

Comprobar si hay mensajes no leídos. El código de salida 0 significa sí, 1 significa no. Sin salida por stdout; consume el código de salida con if o &&/&#124;&#124; en los scripts.


- **Ejemplos**:

Escenario: Sondear y leer solo cuando hay mensajes no leídos, evitando ejecuciones vacías

```sh
if x claw telegram has-unread mychatid; then
    x claw telegram recent-msg mychatid
fi

```

- **Uso**:

```sh
x claw telegram has-unread <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de chat de Telegram |


### x claw telegram send

Enviar mensajes de texto/imagen/archivo/vídeo


- **Ejemplos**:

Enviar un mensaje de texto al chat especificado

```sh
x claw telegram send --chatid <chatid> --text "Hello"
```

Enviar un mensaje de imagen al chat especificado

```sh
x claw telegram send --chatid <chatid> --image /path/to/image.png
```

Enviar un archivo al chat especificado

```sh
x claw telegram send --chatid <chatid> --file /path/to/file.pdf
```

Enviar un mensaje de vídeo al chat especificado

```sh
x claw telegram send --chatid <chatid> --video /path/to/video.mp4
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x claw telegram send --text](#x-claw-telegram-send-text) | Enviar un mensaje de texto al chat especificado |
| [x claw telegram send --image](#x-claw-telegram-send-image) | Enviar un mensaje de imagen al chat especificado |
| [x claw telegram send --file](#x-claw-telegram-send-file) | Enviar un archivo al chat especificado |
| [x claw telegram send --video](#x-claw-telegram-send-video) | Enviar un mensaje de vídeo al chat especificado |


### x claw telegram send --text

Enviar un mensaje de texto al chat especificado


- **Ejemplos**:

Enviar un mensaje de texto al chat especificado

```sh
x claw telegram send --chatid <chatid> --text "Hello"
```

- **Uso**:

```sh
x claw telegram send --text [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Contenido del mensaje de texto |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID de chat de Telegram |


### x claw telegram send --image

Enviar un mensaje de imagen al chat especificado


- **Ejemplos**:

Enviar un mensaje de imagen al chat especificado

```sh
x claw telegram send --chatid <chatid> --image /path/to/image.png
```

- **Uso**:

```sh
x claw telegram send --image [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo de imagen |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID de chat de Telegram |


### x claw telegram send --file

Enviar un archivo al chat especificado


- **Ejemplos**:

Enviar un archivo al chat especificado

```sh
x claw telegram send --chatid <chatid> --file /path/to/file.pdf
```

- **Uso**:

```sh
x claw telegram send --file [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID de chat de Telegram |


### x claw telegram send --video

Enviar un mensaje de vídeo al chat especificado


- **Ejemplos**:

Enviar un mensaje de vídeo al chat especificado

```sh
x claw telegram send --chatid <chatid> --video /path/to/video.mp4
```

- **Uso**:

```sh
x claw telegram send --video [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo de vídeo |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID de chat de Telegram |


### x claw telegram update-offset

Actualizar el desplazamiento de lectura al número de línea especificado, marcando como leídos los mensajes hasta esa línea


- **Ejemplos**:

Escenario: Marcar como leídos los primeros 100 mensajes del chatid; la próxima vez empezar desde el 101

```sh
x claw telegram update-offset mychatid 100
```

- **Uso**:

```sh
x claw telegram update-offset <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de chat de Telegram |
| `#2` | El número de línea al que actualizar el desplazamiento |
