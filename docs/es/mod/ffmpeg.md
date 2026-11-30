---
url: /es/mod/ffmpeg.md
---
# x ffmpeg

Este módulo prioriza el uso del comando ffmpeg del entorno

Si el entorno actual no tiene el comando ffmpeg, el módulo usará el módulo pixi para instalarlo rápidamente y llamar a ffmpeg de una forma que no afecte al entorno actual.

## Ejemplos

Convertir vídeo del formato mp4 al formato avi

```sh
x ffmpeg -i test.mp4 test.avi
```

Extraer el sonido de un vídeo y guardarlo como MP3

```sh
x ffmpeg -i test.mp4 -vn test.mp3
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x ffmpeg --](/es/mod/ffmpeg/--.md) | Ejecutar el comando 'ffmpeg' directamente |
