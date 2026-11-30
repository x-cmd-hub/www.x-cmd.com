---
url: /es/mod/lsio.md
---
# x lsio

LinuxServer.io es un proyecto comunitario centrado en proporcionar imágenes de contenedores Docker de alta calidad. Las imágenes que ofrece cubren una variedad de aplicaciones y herramientas de servidor comunes, como nginx, ffmpeg y más.

Este módulo está diseñado para ayudar a los usuarios a aprovechar mejor las imágenes proporcionadas por LinuxServer.io.

## Ejemplos

Listar todas las imágenes de Docker proporcionadas por el equipo de linuxserver.io.

```sh
x lsio ls
```

Obtener el README.md de la imagen linuxserver/code-server.

```sh
x lsio readme code-server
```

Generar un archivo de plantilla de compose para la configuración de la imagen linuxserver/nginx.

```sh
x lsio init nginx
```

Activar el chat de IA según el contenido del archivo README.md de la imagen linuxserver/ffmpeg.

```sh
x lsio chat ffmpeg
```

Buscar en el sitio web de linuxserver.io el contenido especificado

```sh
x lsio : ffmpeg
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x lsio ls](/es/mod/lsio/ls.md) | Listar todas las imágenes de Docker proporcionadas por linuxserver.io |
| [x lsio readme](/es/mod/lsio/readme.md) | Obtener el README.md de la imagen de Docker de linuxserver especificada |
| [x lsio init](/es/mod/lsio/init.md) | Generar un archivo de plantilla de compose para construir una imagen de configuración |
| [x lsio chat](/es/mod/lsio/chat.md) | Iniciar un chat de IA según el contenido del archivo README.md de la imagen |
| [x lsio ddgo](/es/mod/lsio/ddgo.md) | Buscar en el sitio web de linuxserver.io el contenido especificado |
