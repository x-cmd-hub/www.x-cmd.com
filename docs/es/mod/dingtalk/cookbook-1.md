---
url: /es/mod/dingtalk/cookbook-1.md
---

# x dingtalk - Envía mensajes con el bot de grupo de DingTalk

## Inicializa la configuración y define la URL del webhook

Para empezar a enviar mensajes con el bot de grupo de DingTalk, primero necesitas la URL del webhook. Sigue estos pasos:

::::ul
:::li Añadir el bot
En tu grupo de DingTalk, haz clic en el botón "..." de la esquina superior derecha
:::

:::li Elegir el asistente inteligente de grupo
Selecciona "Asistente inteligente de grupo" -> "Añadir bot"
:::

:::li Crear un bot personalizado
Selecciona "Bot personalizado" y sigue las indicaciones hasta completar la creación. Cuando se cree, encontrarás la URL del webhook en la página de detalle del bot
:::
::::

Una vez tengas la URL del webhook, puedes usar el comando `init` para pegarla en el sitio indicado y completar la inicialización en un momento.

```sh
x dingtalk init
```

**demo de imagen**

También puedes añadir la URL del webhook ejecutando este comando:

```sh
x dingtalk --cfg webhook=<webhook_URL>
```

## Envía mensajes de texto sencillos

Terminada la inicialización, puedes enviar mensajes al chat del grupo con facilidad indicando el tipo de mensaje y el contenido.

```sh
x dingtalk send --text "x-cmd nueva versión publicada correctamente"
```

**demo de imagen**

## Envía mensajes en Markdown

Si quieres enviar mensajes con más formato, puedes usar el formato Markdown.

```sh
x dingtalk send --markdown --title "x-cmd nueva versión" "## ✅ x-cmd nueva versión v1.0.0 publicada correctamente <at>all</at>\nSi ya tienes instalado **x-cmd**, actualiza rápido con `x upgrade`.\n>Sitio web: [https://x-cmd.com](https://x-cmd.com)\n>Github: [github.com/x-cmd/x-cmd](https://github.com/x-cmd/x-cmd)"
```

::: warning
Atención: la sintaxis Markdown de DingTalk puede variar ligeramente respecto a otras plataformas. `@all` necesita usar `<at>all</at>` o una sintaxis parecida.
:::

**demo de imagen**

## Envía mensajes con enlace

DingTalk también admite mensajes con enlace, lo que facilita a los usuarios acceder rápidamente a los recursos relacionados.

```sh
x dingtalk send --link \
  --title "Sitio web oficial de x-cmd" \
  --url "https://x-cmd.com" \
  --picurl "https://codeberg.org/curry798/tea/raw/branch/main/og.png" \
  --text "¡Bienvenido al sitio web oficial de x-cmd!"
```

**demo de imagen**

## Envía mensajes de texto enriquecido (ActionCard)

Los mensajes de texto enriquecido de DingTalk suelen presentarse en forma de ActionCard, que puede incluir elementos interactivos como botones.

```sh
x dingtalk send --sing_action \
  --title "x-cmd nueva versión" \
  --text "x-cmd ha publicado una nueva versión, ¡actualiza ahora!" \
  --btn "Ver detalles" "https://x-cmd.com"
```

::: tip
Aquí se muestra una ActionCard con un solo botón. También puedes usar `--multi_action` para enviar ActionCards con varios botones.
:::

**demo de imagen**

## Envía mensajes con distintos bots de grupo

`x dingtalk` también permite enviar mensajes con distintos bots de grupo, de forma similar a `x qywx`. Puedes usar el parámetro `--webhook` para indicar temporalmente una URL de webhook, o gestionar varios bots mediante archivos de configuración. (La parte de los archivos de configuración es la misma que en qywx, puedes remitirte a su capítulo.)

Con estos pasos puedes usar `x dingtalk` con facilidad para enviar todo tipo de mensajes a tus grupos de DingTalk. No olvides sustituir las rutas de imagen de ejemplo por enlaces de imagen válidos.
