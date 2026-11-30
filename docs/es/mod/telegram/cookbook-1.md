---
url: /es/mod/telegram/cookbook-1.md
---

# x telegram - Envía mensajes con el bot de grupo de Telegram

## Configuración inicial: define el token del bot y el chat ID

Para empezar a enviar mensajes con el bot de Telegram necesitas primero tu token de bot y tu chat ID. Sigue estos pasos:

::::ol
:::li Crear un bot de Telegram
Busca `BotFather` en Telegram y sigue sus instrucciones para crear un bot nuevo. Recibirás un token de bot único
:::

:::li Obtener el chat ID
Puedes usar alguna herramienta online o la Telegram Bot API para obtener el chat ID del grupo o canal de destino. El chat ID es un número que identifica tu grupo o canal de destino
:::
::::

Una vez tengas el token de bot y el chat ID, puedes completar la configuración inicial con el comando `init` o con el comando `--cfg`. El comando `init` te guía paso a paso para introducir los datos.

```sh
x telegram init
```

**demo de imagen de Telegram**

::: tip
También puedes añadir directamente el token de bot y el chat ID con el comando --cfg
:::

También puedes añadir directamente el token de bot y el chat ID con el comando `--cfg`:

```sh
x telegram --cfg token=<your_bot_token> chat=<your_chat_id>
```

## Envía mensajes de texto sencillos

Terminada la configuración inicial, puedes enviar mensajes de texto sencillos:

```sh
x telegram send --text "¡x-cmd publicó una nueva versión correctamente!"
```

**demo de imagen de Telegram**

## Envía mensajes con imágenes

Para enviar imágenes necesitas indicar la ruta del archivo de imagen:

```sh
x telegram send --image --file_path ./image.jpg
```

**demo de imagen de Telegram**

## Envía otros tipos de mensaje

`x telegram` admite varios tipos de mensaje: vídeo, audio, documentos, etc. Consulta `x telegram --help` para ver la lista completa de comandos y la descripción de los parámetros. Por ejemplo, para enviar un vídeo:

```sh
x telegram send --video --file_path ./video.mp4
```

## Envía mensajes con otros bots o grupos

`x telegram` puede gestionar la configuración de varios bots y grupos.

### Usar los parámetros `--token` y `--chat_id`

Puedes indicar de forma temporal otros tokens de bot y chat IDs para enviar mensajes:

```sh
x telegram send --text --token <your_bot_token> --chat <your_chat_id> "Un mensaje de prueba"
```

**demo de imagen de Telegram**

### Usar un perfil de configuración

Igual que con `qywx`, puedes crear perfiles de configuración para gestionar varios bots y grupos.

Primero crea un perfil llamado `mybot` y guarda en él el token de bot y el chat ID:

```sh
x telegram --cfg set --profile mybot token=<your_bot_token> chat=<your_chat_id>
```

Después ya puedes enviar mensajes usando el perfil `mybot`:

```sh
x telegram :mybot send --text "Un mensaje de prueba de mybot"
```

**demo de imagen de Telegram**

::: warning
Recuerda sustituir `<your_bot_token>` y `<your_chat_id>` por tu token de bot y tu chat ID reales
:::
