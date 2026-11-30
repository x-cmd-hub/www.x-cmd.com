---
url: /es/mod/qywx/cookbook-1.md
---

# x qywx - Envía mensajes con el bot de grupo

## Configuración inicial: definir la URL del webhook

Para empezar a enviar mensajes con bots de grupo, primero necesitas obtener una URL de webhook. Sigue estos pasos:

::::ul
:::li Añadir el bot
En el chat de tu grupo de WeCom, pulsa el botón "..." de la esquina superior derecha
:::

:::li Elegir añadir bot de grupo
Selecciona "Añadir bot de grupo"
:::

:::li Obtener la URL del webhook
Tras crearlo correctamente, encontrarás la URL del webhook en la página de detalles del bot
:::
::::

Una vez tengas la URL del webhook, usa el comando `init` y pega la URL del webhook en el sitio indicado para completar la configuración inicial rápidamente.

```sh
x qywx init
```

![x qywx init](/es/image/mod/qywx.init.webp)

::: tip
También puedes añadir la URL del webhook ejecutando el siguiente comando
:::

Otra forma de añadir la URL del webhook es ejecutando:

```sh
x qywx --cfg webhook=<webhook_URL>
```

## Enviar mensajes de texto simples

Completada la configuración inicial, puedes enviar mensajes al chat del grupo indicando el tipo de mensaje y su contenido.

```sh
x qywx send --text "x-cmd nueva versión publicada correctamente"
```

![x qywx send --text](/es/image/mod/qywx.1_1.webp)
![text](/es/image/mod/qywx.1_2.webp)

## Enviar mensajes en Markdown

Si quieres enviar mensajes con más formato, puedes usar el formato Markdown.

```sh
x qywx send --markdown '## ✅  x-cmd new version v1.0.0 released successfully <@all>
Users who have installed **x-cmd**, quickly upgrade using `x upgrade`!
>Website: [https://x-cmd.com](https://x-cmd.com)
>Github: [github.com/x-cmd/x-cmd](https://github.com/x-cmd/x-cmd)'
```

![x qywx send --markdown](/es/image/mod/qywx.2_1.webp)
![markdown](/es/image/mod/qywx.2_2.webp)

## Enviar mensajes de texto enriquecido

Si quieres enviar mensajes de texto enriquecido con imágenes y enlaces, usa el siguiente comando:

```sh
x qywx send --richtext \
   --title "Demo de qywx"  \
   --url "https://x-cmd.com/mod/qywx" \
   --picurl "https://codeberg.org/curry798/tea/raw/branch/main/og.png" \
   --description "Bienvenido al sitio web de x-cmd, allí encontrarás todos los detalles."
```

![x qywx send --richtext](/es/image/mod/qywx.3_1.webp)
![richtext](/es/image/mod/qywx.3_2.webp)

## Enviar mensajes con distintos bots de grupo

`x qywx` puede enviar mensajes usando distintos bots de grupo según lo que necesites.

### Usar el parámetro `--webhook`

Si quieres usar temporalmente la URL del webhook de otro bot de grupo, puedes hacerlo con el parámetro `--webhook`.

```sh
x qywx send --text --webhook <webhook> "Una prueba"
```

![x qywx send --webhook](/es/image/mod/qywx.4_1.webp)

### Usar un perfil de configuración

Además, puedes gestionar distintos bots de grupo mediante perfiles de configuración.
Primero crea un perfil llamado xbot y guarda el `<webhook>` que quieras en ese perfil:

```sh
x qywx --cfg set --profile xbot webhook=<webhook>
```

Después puedes enviar mensajes con la URL del webhook configurada en el perfil `xbot`:

```sh
# El prefijo `:` indica qué perfil se debe usar
x qywx :xbot send --text "Una prueba"
```

![x qywx :xbot](/es/image/mod/qywx.5_1.webp)
![xbot](/es/image/mod/qywx.5_2.webp)

Así puedes cambiar rápidamente de bot sin modificar la configuración global.
