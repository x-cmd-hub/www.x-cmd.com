---
url: /es/mod/feishu/cookbook-1.md
---

# x feishu - Envía mensajes con el bot de grupo de Feishu

## Inicializa la configuración y define la URL del webhook

Para empezar a enviar mensajes con el bot de grupo de Feishu, primero necesitas la URL del webhook. Sigue estos pasos:

::::ol
:::li Añadir un bot
En tu grupo de Feishu, haz clic en el botón "..." de la esquina superior derecha
:::

:::li Seleccionar "Añadir bot"
Selecciona "Añadir bot"
:::

:::li Seleccionar el bot personalizado
Selecciona "Bot personalizado"
:::

:::li Crear y obtener la URL
Tras crearlo correctamente, encontrarás la URL del webhook en la página de detalle del bot (ojo: elige un bot de la versión `v3`)
:::
::::

Una vez tengas la URL del webhook, puedes usar el comando `init` para pegarla en el sitio indicado y completar la inicialización en un momento.

```sh
x feishu init
```

**image demo**

También puedes añadir la URL del webhook ejecutando el siguiente comando:

```sh
x feishu --cfg webhook=<webhook_URL>
```

## Envía mensajes de texto sencillos

Terminada la inicialización, puedes enviar mensajes al chat del grupo con facilidad indicando el tipo de mensaje y su contenido.

```sh
x feishu send --text "x-cmd new version released successfully"
```

**image demo**

## Envía mensajes de texto enriquecido

Los bots de Feishu admiten mensajes de texto enriquecido que contienen texto, imágenes, enlaces, etc.

```sh
x feishu send --richtext \
   --title "Demo of feishu"  \
   --text "Welcome to x-cmd's website for details." \
   --url "website" "https://x-cmd.com/mod/feishu"
```

**image demo**

## Envía mensajes de imagen

Puedes enviar mensajes de imagen mediante `image_key`. La `image_key` se obtiene a través de la interfaz de subida de imágenes de Feishu.

```sh
x feishu send --image --image_key <image_key>
```

**image demo**

## Envía tarjetas de grupo

Puedes compartir tarjetas de grupo en grupos de Feishu.

```sh
x feishu send --share_chat --chat_id <chat_id>
```

**image demo**

## Envía mensajes con distintos bots de grupo

`x feishu` puede elegir distintos bots de grupo para enviar mensajes según lo que necesites.

### Usar el parámetro `--webhook`

Si quieres usar temporalmente la URL del webhook de otro bot de grupo, puedes usar el parámetro `--webhook`.

```sh
x feishu send --text --webhook <webhook> "A test"
```

**image demo**

### Usar un perfil del archivo de configuración

También puedes gestionar distintos bots de grupo mediante archivos de configuración.
Primero crea un perfil llamado `xbot` y guarda en él el `<webhook>` indicado:

```sh
x feishu --cfg set --profile xbot webhook=<webhook>
```

Después ya puedes enviar mensajes usando la URL del webhook configurada en el perfil `xbot`:

```sh
# El prefijo `:` indica qué perfil se debe usar
x feishu :xbot send --text "A test"
```

**image demo**

Con este método puedes cambiar de bot sobre la marcha sin tocar la configuración global.

::: warning
Recuerda sustituir todos los `/image/mod/feishu.*.webp` por las rutas y los nombres de archivo reales de las imágenes.
:::
