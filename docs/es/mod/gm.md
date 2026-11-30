---
url: /es/mod/gm.md
---
# x gm

GraphicsMagick es una potente herramienta de procesamiento de imágenes, similar a ImageMagick.

Este módulo está diseñado principalmente para ayudar a los usuarios a instalar y usar rápidamente graphicsmagick mediante pixi en un entorno sin graphicsmagick.

Para obtener información sobre pixi, visite https://prefix.dev/ o ejecute 'x pixi --help'.

## Ejemplos

Convertir una imagen jpg al formato png

```sh
x gm convert test.jpg test.png
```

Redimensionar una imagen con un nuevo ancho

```sh
x gm convert -resize 300 test.jpg resize-test.jpg
```

Ver los formatos admitidos por convert para imágenes

```sh
x gm convert -list formats
```

Equivalente al comando `gm -help`

```sh
x gm -- -help
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gm --](/es/mod/gm/--.md) | Ejecutar directamente el comando 'gm' |
