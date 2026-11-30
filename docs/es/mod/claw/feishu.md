---
url: /es/mod/claw/feishu.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> feishu

Herramientas de consulta de mensajes de Feishu

## Ejemplos

Escenario: Enviar un mensaje de texto al chat de Feishu con el chatid mychatid

```sh
x claw feishu send --chatid mychatid --text 'hello'
```

Escenario: Revisar en lote los mensajes de la línea 100-200 para el chatid mychatid

```sh
x claw feishu get-msg mychatid 100:200
```

Escenario: Tras procesar 100 mensajes, actualizar el desplazamiento de lectura para este chatid

```sh
x claw feishu update-offset mychatid 100
```

Escenario: Obtener el número de no leídos del chatid para decidir si lanzar un Agente

```sh
x claw feishu unread-count mychatid
```

Escenario: Lectura condicional — obtener mensajes solo cuando se detectan no leídos (has-unread usa el código de salida 0/1)

```sh
if x claw feishu has-unread mychatid; then
    x claw feishu recent-msg mychatid
fi

```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x claw feishu get-msg](#x-claw-feishu-get-msg) | Obtener mensajes por rango de líneas |
| [x claw feishu unread-count](#x-claw-feishu-unread-count) | Mostrar el número de mensajes no leídos (escribe el número en stdout) |
| [x claw feishu recent-msg](#x-claw-feishu-recent-msg) | Mostrar todos los mensajes no leídos recientes |
| [x claw feishu has-unread](#x-claw-feishu-has-unread) | Comprobar si hay mensajes no leídos. El código de salida 0 significa sí, 1 significa no. Sin salida en stdout; consume el código de salida con if o &&/&#124;&#124; en los scripts. |
| [x claw feishu send](#x-claw-feishu-send) | Enviar mensajes de texto/imagen/archivo |
| [x claw feishu update-offset](#x-claw-feishu-update-offset) | Actualizar el desplazamiento de lectura al número de línea especificado, marcando como leídos los mensajes hasta esa línea |


### x claw feishu get-msg

Obtener mensajes por rango de líneas


- **Uso**:

```sh
x claw feishu get-msg <#1> <#2> <#3>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | chatid de Feishu |
| `#2` | Rango de líneas (p. ej. 100:200) o línea inicial |
| `#3` | Número de línea final (opcional, se usa con la línea inicial) |


### x claw feishu unread-count

Mostrar el número de mensajes no leídos (escribe el número en stdout)


- **Uso**:

```sh
x claw feishu unread-count <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | chatid de Feishu |


### x claw feishu recent-msg

Mostrar todos los mensajes no leídos recientes


- **Uso**:

```sh
x claw feishu recent-msg <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | chatid de Feishu |


### x claw feishu has-unread

Comprobar si hay mensajes no leídos. El código de salida 0 significa sí, 1 significa no. Sin salida en stdout; consume el código de salida con if o &&/&#124;&#124; en los scripts.


- **Ejemplos**:

Escenario: Sondear y leer solo cuando existen no leídos, evitando ejecuciones vacías

```sh
if x claw feishu has-unread mychatid; then
    x claw feishu recent-msg mychatid
fi

```

- **Uso**:

```sh
x claw feishu has-unread <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | chatid de Feishu |


### x claw feishu send

Enviar mensajes de texto/imagen/archivo


- **Ejemplos**:

Enviar un mensaje de texto al chat especificado

```sh
x claw feishu send --chatid <chatid> --text "Hello"
```

Enviar un mensaje con imagen al chat especificado

```sh
x claw feishu send --chatid <chatid> --image /path/to/image.png
```

Enviar un archivo al chat especificado

```sh
x claw feishu send --chatid <chatid> --file /path/to/file.pdf
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x claw feishu send --text](#x-claw-feishu-send-text) | Enviar un mensaje de texto al chat especificado |
| [x claw feishu send --image](#x-claw-feishu-send-image) | Enviar un mensaje con imagen al chat especificado |
| [x claw feishu send --file](#x-claw-feishu-send-file) | Enviar un archivo al chat especificado |


### x claw feishu send --text

Enviar un mensaje de texto al chat especificado


- **Ejemplos**:

Enviar un mensaje de texto al chat especificado

```sh
x claw feishu send --chatid <chatid> --text "Hello"
```

- **Uso**:

```sh
x claw feishu send --text [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Contenido del mensaje de texto |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | chatid de Feishu |


### x claw feishu send --image

Enviar un mensaje con imagen al chat especificado


- **Ejemplos**:

Enviar un mensaje con imagen al chat especificado

```sh
x claw feishu send --chatid <chatid> --image /path/to/image.png
```

- **Uso**:

```sh
x claw feishu send --image [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta al archivo de imagen |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | chatid de Feishu |


### x claw feishu send --file

Enviar un archivo al chat especificado


- **Ejemplos**:

Enviar un archivo al chat especificado

```sh
x claw feishu send --chatid <chatid> --file /path/to/file.pdf
```

- **Uso**:

```sh
x claw feishu send --file [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta al archivo |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | chatid de Feishu |


### x claw feishu update-offset

Actualizar el desplazamiento de lectura al número de línea especificado, marcando como leídos los mensajes hasta esa línea


- **Ejemplos**:

Escenario: Marcar como leídos los primeros 100 mensajes del chatid; la próxima vez empezar desde el 101

```sh
x claw feishu update-offset mychatid 100
```

- **Uso**:

```sh
x claw feishu update-offset <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | chatid de Feishu |
| `#2` | El número de línea al que actualizar el desplazamiento |
