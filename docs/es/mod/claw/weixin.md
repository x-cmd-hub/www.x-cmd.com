---
url: /es/mod/claw/weixin.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> weixin

Herramientas de consulta de mensajes de WeChat

## Ejemplos

Escenario: Enviar un mensaje de texto al chat de Weixin con el chatid mychatid

```sh
x claw weixin send --chatid mychatid --text 'hello'
```

Escenario: Revisar en lote los mensajes de la línea 100-200 para el chatid mychatid

```sh
x claw weixin get-msg mychatid 100:200
```

Escenario: Tras procesar 100 mensajes, actualizar el desplazamiento de lectura para este chatid

```sh
x claw weixin update-offset mychatid 100
```

Escenario: Obtener el número de no leídos del chatid para decidir si lanzar un Agente

```sh
x claw weixin unread-count mychatid
```

Escenario: Lectura condicional: obtener mensajes solo cuando se detectan mensajes no leídos (has-unread usa el código de salida 0/1)

```sh
if x claw weixin has-unread mychatid; then
    x claw weixin recent-msg mychatid
fi

```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x claw weixin send](#x-claw-weixin-send) | Enviar mensajes de texto/imagen/archivo/vídeo. Nota: el `x weixin bot send` subyacente todavía no admite `--chatid`, por lo que todos los mensajes siguen siendo enviados por una sola cuenta de WeChat; `--chatid` solo lo usa claw para aislar los registros enviados por chat. |
| [x claw weixin get-sent](#x-claw-weixin-get-sent) | Obtener el historial de mensajes enviados para el chatid especificado |
| [x claw weixin get-msg](#x-claw-weixin-get-msg) | Obtener mensajes por rango de líneas |
| [x claw weixin unread-count](#x-claw-weixin-unread-count) | Mostrar el número de mensajes no leídos (imprime el número por stdout) |
| [x claw weixin recent-msg](#x-claw-weixin-recent-msg) | Mostrar todos los mensajes no leídos recientes |
| [x claw weixin has-unread](#x-claw-weixin-has-unread) | Comprobar si hay mensajes no leídos. El código de salida 0 significa sí, 1 significa no. Sin salida por stdout; consume el código de salida con if o &&/&#124;&#124; en los scripts. |
| [x claw weixin update-offset](#x-claw-weixin-update-offset) | Actualizar el desplazamiento de lectura al número de línea especificado, marcando como leídos los mensajes hasta esa línea |


### x claw weixin send

Enviar mensajes de texto/imagen/archivo/vídeo. Nota: el `x weixin bot send` subyacente todavía no admite `--chatid`, por lo que todos los mensajes siguen siendo enviados por una sola cuenta de WeChat; `--chatid` solo lo usa claw para aislar los registros enviados por chat.


- **Ejemplos**:

Enviar un mensaje de texto (--chatid solo lo usa claw para el aislamiento interno de registros)

```sh
x claw weixin send --chatid <chatid> --text "Hello"
```

Enviar un mensaje de imagen (--chatid solo lo usa claw para el aislamiento interno de registros)

```sh
x claw weixin send --chatid <chatid> --image /path/to/image.png
```

Enviar un mensaje de archivo (--chatid solo lo usa claw para el aislamiento interno de registros)

```sh
x claw weixin send --chatid <chatid> --file /path/to/file.pdf
```

Enviar un mensaje de vídeo (--chatid solo lo usa claw para el aislamiento interno de registros)

```sh
x claw weixin send --chatid <chatid> --video /path/to/video.mp4
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x claw weixin send --text](#x-claw-weixin-send-text) | Enviar un mensaje de texto al chat especificado |
| [x claw weixin send --image](#x-claw-weixin-send-image) | Enviar un mensaje de imagen al chat especificado |
| [x claw weixin send --file](#x-claw-weixin-send-file) | Enviar un archivo al chat especificado |
| [x claw weixin send --video](#x-claw-weixin-send-video) | Enviar un mensaje de vídeo al chat especificado |


### x claw weixin send --text

Enviar un mensaje de texto al chat especificado


- **Ejemplos**:

Enviar un mensaje de texto al chat especificado

```sh
x claw weixin send --chatid <chatid> --text "Hello"
```

- **Uso**:

```sh
x claw weixin send --text [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Contenido del mensaje de texto |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID de chat de Weixin |


### x claw weixin send --image

Enviar un mensaje de imagen al chat especificado


- **Ejemplos**:

Enviar un mensaje de imagen al chat especificado

```sh
x claw weixin send --chatid <chatid> --image /path/to/image.png
```

- **Uso**:

```sh
x claw weixin send --image [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo de imagen |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID de chat de Weixin |


### x claw weixin send --file

Enviar un archivo al chat especificado


- **Ejemplos**:

Enviar un archivo al chat especificado

```sh
x claw weixin send --chatid <chatid> --file /path/to/file.pdf
```

- **Uso**:

```sh
x claw weixin send --file [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID de chat de Weixin |


### x claw weixin send --video

Enviar un mensaje de vídeo al chat especificado


- **Ejemplos**:

Enviar un mensaje de vídeo al chat especificado

```sh
x claw weixin send --chatid <chatid> --video /path/to/video.mp4
```

- **Uso**:

```sh
x claw weixin send --video [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo de vídeo |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID de chat de Weixin |


### x claw weixin get-sent

Obtener el historial de mensajes enviados para el chatid especificado


- **Uso**:

```sh
x claw weixin get-sent <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de chat de Weixin |


### x claw weixin get-msg

Obtener mensajes por rango de líneas


- **Uso**:

```sh
x claw weixin get-msg <#1> <#2> <#3>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de chat de Weixin |
| `#2` | Rango de líneas (p. ej. 100:200) o línea inicial |
| `#3` | Número de línea final (opcional, se usa con la línea inicial) |


### x claw weixin unread-count

Mostrar el número de mensajes no leídos (imprime el número por stdout)


- **Uso**:

```sh
x claw weixin unread-count <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de chat de Weixin |


### x claw weixin recent-msg

Mostrar todos los mensajes no leídos recientes


- **Uso**:

```sh
x claw weixin recent-msg <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de chat de Weixin |


### x claw weixin has-unread

Comprobar si hay mensajes no leídos. El código de salida 0 significa sí, 1 significa no. Sin salida por stdout; consume el código de salida con if o &&/&#124;&#124; en los scripts.


- **Ejemplos**:

Escenario: Sondear y leer solo cuando hay mensajes no leídos, evitando ejecuciones vacías

```sh
if x claw weixin has-unread mychatid; then
    x claw weixin recent-msg mychatid
fi

```

- **Uso**:

```sh
x claw weixin has-unread <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de chat de Weixin |


### x claw weixin update-offset

Actualizar el desplazamiento de lectura al número de línea especificado, marcando como leídos los mensajes hasta esa línea


- **Ejemplos**:

Escenario: Marcar como leídos los primeros 100 mensajes del chatid; la próxima vez empezar desde el 101

```sh
x claw weixin update-offset mychatid 100
```

- **Uso**:

```sh
x claw weixin update-offset <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de chat de Weixin |
| `#2` | El número de línea al que actualizar el desplazamiento |
