---
url: /es/mod/feishu/abot.md
---
# x feishu abot

Enviar mensajes y gestionar el servicio de escucha con el bot inteligente de Feishu

## Ejemplos

Enviar mensajes de texto con el bot inteligente

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

Responder a un mensaje específico usando el bot inteligente

```sh
x feishu abot reply --msgid <message_id> "Hello"
```

Añade una reacción de emoji al mensaje especificado

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

Eliminar una reacción de emoji de un mensaje especificado

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

Iniciar el servicio de escucha del bot inteligente

```sh
x feishu abot service start
```

Mostrar la ruta del archivo de datos para el chat especificado

```sh
x feishu abot data which <chat_id>
```

Obtener información básica de la aplicación actual

```sh
x feishu abot info
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x feishu abot info](#x-feishu-abot-info) | Obtener información básica de la aplicación de Feishu |
| [x feishu abot send](#x-feishu-abot-send) | Enviar mensajes con el bot inteligente de Feishu |
| [x feishu abot reply](#x-feishu-abot-reply) | Responder a un mensaje específico usando el bot inteligente de Feishu |
| [x feishu abot reaction](#x-feishu-abot-reaction) | Gestionar reacciones de emoji en los mensajes |
| [x feishu abot service](#x-feishu-abot-service) | Gestionar el servicio de escucha del bot inteligente |
| [x feishu abot data](#x-feishu-abot-data) | Gestionar los archivos de datos del bot inteligente |


### x feishu abot info

Obtener información básica de la aplicación de Feishu



::: tip app_id es el identificador único de una aplicación de Feishu (formato: cli_xxxxx), obtenido al crear la aplicación en la plataforma abierta de Feishu
Omita --appid para usar me, equivalente a consultar la aplicación configurada actualmente

Consultar otras aplicaciones requiere el ámbito «Get app info» (admin:app.info:readonly)
:::

::: tip open_id (predeterminado) — identifica a un usuario dentro de la aplicación actual; el mismo usuario tiene distintos open_ids en distintas aplicaciones
--id_type especifica el tipo de ID de los campos de usuario en la respuesta (p. ej. creator_id, owner_id)


union_id — identifica a un usuario dentro de las aplicaciones del mismo proveedor, útil para correlacionar al mismo usuario entre aplicaciones del mismo proveedor

user_id — identifica a un usuario dentro de un tenant; compartido por todas las aplicaciones del tenant (requiere el ámbito contact:user.employee_id:readonly)

Mantenga el open_id predeterminado en la mayoría de los casos; cámbielo solo cuando necesite correlacionar usuarios entre aplicaciones o tenants
:::


- **Ejemplos**:

Obtener información de la aplicación actual (equivalente a --appid me)

```sh
x feishu abot info
```

Obtener información de una aplicación específica

```sh
x feishu abot info --appid <app_id>
```

- **Uso**:

```sh
x feishu abot info [OPTIONS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--appid` &lt;app_id&gt; |  | ID de la aplicación (por defecto me, la aplicación actual) |
| `--lang` &lt;lang&gt; |  | Idioma (zh_cn / en_us / ja_jp, predeterminado zh_cn) |
| `--id_type` &lt;id_type&gt; |  | Tipo de ID de usuario (open_id / union_id / user_id, por defecto open_id) |


### x feishu abot send

Enviar mensajes con el bot inteligente de Feishu


- **Ejemplos**:

Enviar mensaje de texto al chat especificado

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

Enviar mensaje de imagen al chat especificado

```sh
x feishu abot send --image --chatid <chat_id> /path/to/image.png
```

Enviar archivo al chat especificado

```sh
x feishu abot send --file --chatid <chat_id> /path/to/file.pdf
```

Enviar una tarjeta Markdown desde un archivo (Markdown completo con bloques de código y tablas)

```sh
x feishu abot send --card --chatid <chat_id> -f ./README.md
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x feishu abot send --text](#x-feishu-abot-send-text) | Enviar mensajes de texto al chat especificado |
| [x feishu abot send --image](#x-feishu-abot-send-image) | Enviar mensajes de imagen al chat especificado |
| [x feishu abot send --file](#x-feishu-abot-send-file) | Enviar archivos al chat especificado |
| [x feishu abot send --card](#x-feishu-abot-send-card) | Enviar un mensaje de tarjeta Markdown (tarjeta interactiva Feishu Schema 2.0, compatible con Markdown completo con bloques de código y tablas) |


### x feishu abot send --text

Enviar mensajes de texto al chat especificado


- **Ejemplos**:

Enviar mensaje de texto al chat especificado

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

Con --messageid responde a ese mensaje en lugar de enviarlo

```sh
x feishu abot send --text --messageid <message_id> "Hello"
```

Enviar mensaje de texto y guardarlo en el archivo de datos

```sh
x feishu abot send --text --chatid <chat_id> --fp "Hello"
```

- **Uso**:

```sh
x feishu abot send --text [OPTIONS] [FLAGS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | ID del chat |
| `--messageid` &lt;message_id&gt; |  | ID del mensaje de destino; si se define, se envía como respuesta a ese mensaje (usa la API de respuesta; se puede omitir --chatid) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--fp` | Registrar el contenido del mensaje enviado en el archivo de datos |


### x feishu abot send --image

Enviar mensajes de imagen al chat especificado


- **Ejemplos**:

Enviar mensaje de imagen al chat especificado

```sh
x feishu abot send --image --chatid <chat_id> /path/to/image.png
```

Enviar imagen y guardarla en el archivo de datos

```sh
x feishu abot send --image --chatid <chat_id> --fp /path/to/image.png
```

- **Uso**:

```sh
x feishu abot send --image [OPTIONS] [FLAGS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | ID del chat |
| `--messageid` &lt;message_id&gt; |  | ID del mensaje de destino; si se define, se envía como respuesta a ese mensaje (usa la API de respuesta; se puede omitir --chatid) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--fp` | Guardar una copia local de la imagen y registrar su ruta en el archivo de datos |


### x feishu abot send --file

Enviar archivos al chat especificado


- **Ejemplos**:

Enviar archivo al chat especificado

```sh
x feishu abot send --file --chatid <chat_id> /path/to/file.pdf
```

Enviar archivo y guardarlo en el archivo de datos

```sh
x feishu abot send --file --chatid <chat_id> --fp /path/to/file.pdf
```

- **Uso**:

```sh
x feishu abot send --file [OPTIONS] [FLAGS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | ID del chat |
| `--messageid` &lt;message_id&gt; |  | ID del mensaje de destino; si se define, se envía como respuesta a ese mensaje (usa la API de respuesta; se puede omitir --chatid) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--fp` | Guardar una copia local del archivo y registrar su ruta en el archivo de datos |


### x feishu abot send --card

Enviar un mensaje de tarjeta Markdown (tarjeta interactiva Feishu Schema 2.0, compatible con Markdown completo con bloques de código y tablas)


- **Ejemplos**:

Enviar un archivo Markdown como tarjeta (lo más común)

```sh
x feishu abot send --card --chatid <chat_id> -f ./README.md
```

Enviar una cadena Markdown de una sola línea (negrita, enlaces y emoji compatibles)

```sh
x feishu abot send --card --chatid <chat_id> '**任务完成** ✅ 详见 [构建报告](https://github.com/x-cmd/x-cmd)'
```

Canalizar la salida del comando desde stdin como cuerpo de la tarjeta

```sh
git log --oneline -10 | x feishu abot send --card --chatid <chat_id> -
```

- **Uso**:

```sh
x feishu abot send --card [OPTIONS] [FLAGS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | ID del chat |
| `--messageid` &lt;message_id&gt; |  | ID del mensaje de destino; si se define, se envía como respuesta a ese mensaje (usa la API de respuesta; se puede omitir --chatid) |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-f`, `--file` &lt;path&gt; | Leer contenido Markdown de un archivo |
| `--fp` | Registrar el contenido de la tarjeta enviada en el archivo de datos |
| `-j`, `--json` | Mostrar la respuesta JSON sin procesar de la API de Feishu |


### x feishu abot reply

Responder a un mensaje específico usando el bot inteligente de Feishu


- **Ejemplos**:

Responder al mensaje especificado

```sh
x feishu abot reply --msgid <message_id> "Hello"
```

Responder al mensaje especificado en forma de hilo

```sh
x feishu abot reply --msgid <message_id> --thread "Hello"
```

- **Uso**:

```sh
x feishu abot reply [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Responder con contenido de texto (admite Markdown) |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | ID del mensaje al que responder |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--thread` | Responder en forma de hilo |
| `-j`, `--json` | Mostrar la respuesta JSON sin procesar de la API de Feishu |


### x feishu abot reaction

Gestionar reacciones de emoji en los mensajes



::: tip Para consultar los valores disponibles de emoji_type, vea la referencia de emojis de Feishu:
https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1/message-reaction/emojis-introduce

Valores comunes: SMILE, THUMBSUP, DONE, OK, HEART, etc.

add devuelve un reaction_id que necesita rm; solo puede eliminar reacciones que haya añadido usted mismo
:::


- **Ejemplos**:

Añade una reacción THUMBSUP al mensaje especificado

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

Eliminar la reacción de emoji especificada del mensaje

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x feishu abot reaction add](#x-feishu-abot-reaction-add) | Añade una reacción de emoji al mensaje especificado |
| [x feishu abot reaction rm](#x-feishu-abot-reaction-rm) | Eliminar una reacción de emoji de un mensaje especificado |


### x feishu abot reaction add

Añade una reacción de emoji al mensaje especificado


- **Ejemplos**:

Añade una reacción THUMBSUP al mensaje especificado

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

Añade una reacción SMILE al mensaje especificado

```sh
x feishu abot reaction add --msgid <message_id> SMILE
```

- **Uso**:

```sh
x feishu abot reaction add [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Tipo de emoji (p. ej. SMILE, THUMBSUP, DONE) |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | ID del mensaje de destino |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-j`, `--json` | Mostrar la respuesta JSON sin procesar de la API de Feishu |


### x feishu abot reaction rm

Eliminar una reacción de emoji de un mensaje especificado


- **Ejemplos**:

Eliminar la reacción de emoji especificada del mensaje

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

- **Uso**:

```sh
x feishu abot reaction rm [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la reacción a eliminar (devuelto por reaction add) |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | ID del mensaje de destino |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-j`, `--json` | Mostrar la respuesta JSON sin procesar de la API de Feishu |


### x feishu abot service

Gestionar el servicio de escucha del bot inteligente



::: tip Hay dos modos de escucha:
1. --admin — Modo de chat privado (predeterminado), escucha los chats privados entre el creador del bot y el bot

   El primer arranque requiere configurar owner chat_id, nombre del servicio: x-feishu-admin-listener

   Comando de configuración: x feishu --cfg chatid=&lt;chat_id&gt;
2. --group — Modo de chat de grupo

   Sin chat_id: obtiene automáticamente toda la lista de grupos y escucha cada grupo, nombre del servicio: x-feishu-group-listener

   Con chat_id: escucha el grupo especificado, nombre del servicio: x-feishu-group-&lt;chat_id&gt;-listener
:::

::: tip
Cómo obtener el chat_id: página -&gt; Ajustes de la esquina superior derecha -&gt; Abajo para encontrarlo
:::


- **Ejemplos**:

Iniciar el servicio de escucha (modo chat privado)

```sh
x feishu abot service start
```

Iniciar en modo chat privado

```sh
x feishu abot service start --admin
```

Iniciar en modo chat de grupo y escuchar todos los grupos

```sh
x feishu abot service start --group
```

Iniciar en modo chat de grupo y escuchar los mensajes del grupo especificado

```sh
x feishu abot service start --group <chat_id>
```

Detener el servicio de escucha (modo chat privado)

```sh
x feishu abot service stop
```

Detener el servicio de escucha en modo chat de grupo

```sh
x feishu abot service stop --group
```

Comprobar el estado del servicio de escucha (modo chat privado)

```sh
x feishu abot service status
```

Comprobar el estado del servicio del modo chat de grupo

```sh
x feishu abot service status --group
```

Reiniciar el servicio de escucha (modo de chat privado)

```sh
x feishu abot service restart
```

Ver los registros del servicio para el chat especificado

```sh
x feishu abot service log <chat_id>
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x feishu abot service start](#x-feishu-abot-service-start) | Iniciar el servicio de escucha del bot inteligente |
| [x feishu abot service stop](#x-feishu-abot-service-stop) | Detener el servicio de escucha del bot inteligente |
| [x feishu abot service restart](#x-feishu-abot-service-restart) | Reiniciar el servicio de escucha del bot inteligente |
| [x feishu abot service status](#x-feishu-abot-service-status) | Mostrar el estado del servicio de escucha del bot inteligente |
| [x feishu abot service log](#x-feishu-abot-service-log) | Mostrar los registros del servicio de escucha del bot inteligente |


### x feishu abot service start

Iniciar el servicio de escucha del bot inteligente


- **Ejemplos**:

Iniciar el servicio de escucha del bot inteligente (modo chat privado)

```sh
x feishu abot service start
```

Iniciar en modo chat privado

```sh
x feishu abot service start --admin
```

Iniciar en modo chat de grupo y escuchar todos los grupos

```sh
x feishu abot service start --group
```

Iniciar en modo chat de grupo y escuchar los mensajes del grupo especificado

```sh
x feishu abot service start --group <chat_id>
```

- **Uso**:

```sh
x feishu abot service start [OPTIONS] [FLAGS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--group` |  | Iniciar en modo chat de grupo; escucha todos los grupos si no se indica chat_id |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--admin` | Iniciar en modo chat privado |


### x feishu abot service stop

Detener el servicio de escucha del bot inteligente


- **Ejemplos**:

Detener el servicio de escucha (modo chat privado)

```sh
x feishu abot service stop
```

Detener el servicio de escucha en modo chat privado

```sh
x feishu abot service stop --admin
```

Detener el servicio de escucha en modo chat de grupo

```sh
x feishu abot service stop --group
```

Detener el servicio de escucha del grupo especificado

```sh
x feishu abot service stop --group <chat_id>
```

- **Uso**:

```sh
x feishu abot service stop [OPTIONS] [FLAGS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--group` |  | Detener el servicio de escucha en modo chat de grupo |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--admin` | Detener el servicio de escucha en modo chat privado |


### x feishu abot service restart

Reiniciar el servicio de escucha del bot inteligente


- **Ejemplos**:

Reiniciar el servicio de escucha (modo de chat privado)

```sh
x feishu abot service restart
```

Reiniciar en modo de chat privado

```sh
x feishu abot service restart --admin
```

Reiniciar en modo de chat de grupo

```sh
x feishu abot service restart --group
```

Reiniciar en modo de chat de grupo para el grupo especificado

```sh
x feishu abot service restart --group <chat_id>
```

- **Uso**:

```sh
x feishu abot service restart [OPTIONS] [FLAGS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--group` |  | Reiniciar en modo de chat de grupo |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--admin` | Reiniciar en modo de chat privado |


### x feishu abot service status

Mostrar el estado del servicio de escucha del bot inteligente


- **Ejemplos**:

Comprobar el estado del servicio de escucha (modo chat privado)

```sh
x feishu abot service status
```

Comprobar el estado del servicio del modo chat privado

```sh
x feishu abot service status --admin
```

Comprobar el estado del servicio del modo chat de grupo

```sh
x feishu abot service status --group
```

Comprobar el estado del servicio de escucha del grupo especificado

```sh
x feishu abot service status --group <chat_id>
```

- **Uso**:

```sh
x feishu abot service status [OPTIONS] [FLAGS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--group` |  | Comprobar el estado del servicio del modo chat de grupo |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--admin` | Comprobar el estado del servicio del modo chat privado |


### x feishu abot service log

Mostrar los registros del servicio de escucha del bot inteligente


- **Uso**:

```sh
x feishu abot service log [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del chat, se obtiene con `x feishu group ls` |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-n` | Mostrar las últimas n líneas |
| `-f` | Seguir la salida del registro |


### x feishu abot data

Gestionar los archivos de datos del bot inteligente


- **Ejemplos**:

Mostrar la ruta del archivo de datos para el chat especificado

```sh
x feishu abot data which <chat_id>
```

Mostrar los registros de mensajes enviados

```sh
x feishu abot data get <chat_id>
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x feishu abot data get](#x-feishu-abot-data-get) | Mostrar los registros de mensajes enviados |


### x feishu abot data get

Mostrar los registros de mensajes enviados


- **Ejemplos**:

Mostrar los registros de mensajes enviados del chat especificado

```sh
x feishu abot data get <chat_id>
```

- **Uso**:

```sh
x feishu abot data get <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del chat |
