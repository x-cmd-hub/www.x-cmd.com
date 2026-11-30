---
url: /es/mod/discord/cookbook-1.md
---

# x discord - Envía mensajes con el bot de grupo de Discord

## Inicializa la configuración y define la URL del webhook

Para empezar a enviar mensajes con el bot de grupo de Discord, primero necesitas la URL del webhook. Sigue estos pasos:

::::ol
:::li Entrar en los ajustes del canal
En tu servidor de Discord, localiza el canal en el que quieres enviar mensajes
:::

:::li Abrir los ajustes
Haz clic en el icono de engranaje (ajustes) de la esquina superior derecha del canal
:::

:::li Crear el webhook
Selecciona "Webhook" en el menú de la izquierda -> haz clic en "Create Webhook"
:::

:::li Configurar y guardar
Define un nombre y un avatar para tu webhook (opcional) y luego haz clic en "Create". Verás la URL del webhook generada
:::
::::

Una vez tengas la URL del webhook, puedes usar el comando `init` para pegarla en el sitio indicado y completar la inicialización en un momento.

```sh
x discord init
```

**demo de imagen de Discord**

::: tip
También puedes añadir la URL del webhook ejecutando el siguiente comando
:::

También puedes añadir la URL del webhook ejecutando el siguiente comando:

```sh
x discord --cfg webhook=<webhook_URL>
```

## Envía mensajes de texto sencillos

Terminada la inicialización, puedes enviar mensajes al canal de Discord con facilidad indicando el contenido del mensaje.

```sh
x discord send --text "¡x-cmd publicó una nueva versión correctamente!"
```

**demo de imagen de Discord**

## Envía mensajes incrustados (tarjeta)

Discord admite tipos de mensaje más ricos, como los mensajes incrustados (Card), que pueden incluir títulos, descripciones, imágenes, campos y otra información.

```sh
x discord send --card \
  --username "x-cmd Bot" \
  --avatar_url "https://example.com/avatar.png" \
  --title "¡Nueva versión publicada!" \
  --description "¡x-cmd publicó la nueva versión v1.0.0 correctamente!" \
  --url "https://x-cmd.com" \
  --color 16711680  # Rojo
```

**demo de imagen de Discord**

## Envía archivos

Puedes usar el parámetro `--file` para enviar archivos locales al canal de Discord.

```sh
x discord send --file --file_path ./my_image.png
```

**demo de imagen de Discord**

## Envía mensajes con distintos bots de grupo

`x discord` puede elegir distintos bots de grupo para enviar mensajes según lo que necesites.

### Usar el parámetro `--webhook`

Si quieres usar temporalmente la URL del webhook de otro bot de grupo, puedes usar el parámetro `--webhook`.

```sh
x discord send --text --webhook <webhook> "Una prueba"
```

**demo de imagen de Discord**

### Usar un perfil del archivo de configuración

::: tip
Gestiona distintos bots de Discord mediante archivos de configuración
:::

También puedes gestionar distintos bots de Discord mediante archivos de configuración.
Primero crea un perfil llamado `mybot` y guarda en él el `<webhook>` indicado:

```sh
x discord --cfg set --profile mybot webhook=<webhook>
```

Después ya puedes enviar mensajes usando la URL del webhook configurada en el perfil `mybot`:

```sh
# El prefijo `:` indica qué perfil se debe usar
x discord :mybot send --text "Una prueba"
```

**demo de imagen de Discord**

Con este método puedes cambiar de bot sobre la marcha sin tocar la configuración global.
