---
url: /es/mod/whisper/livekit.md
---
# x whisper livekit

Reconocimiento de voz en tiempo real con WhisperLiveKit

## Ejemplos

Iniciar el servidor WhisperLiveKit (modelo base por defecto)

```sh
x whisper livekit
```

Descargar el modelo automáticamente e iniciar el servidor (por defecto: base)

```sh
x whisper livekit run
```

Descargar automáticamente el modelo medium con diarización de hablantes y chino

```sh
x whisper livekit run --model medium --diarization --language zh
```

Transcribir un archivo de audio (no requiere servidor)

```sh
x whisper livekit transcribe meeting.wav
```

Generar subtítulos en formato srt

```sh
x whisper livekit transcribe --format srt podcast.mp3 -o podcast.srt
```

## Uso

```sh
x whisper livekit|lk [OPTIONS] [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Archivo de audio (opcional) |


## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--with` |  | Dependencias adicionales, como mlx-whisper, voxtral-mlx, translation |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-m`, `--model` | Modelo Whisper que se usará (tiny, base, small, medium, large, large-v2, large-v3) |
| `--diarization` | Activar la diarización de hablantes |
| `-l`, `--language` | Código de idioma (p. ej., en, zh, ja) |
| `--backend` | Backend que se usará (simulstreaming, faster-whisper) |
| `--port` | Puerto del servidor (por defecto 8000) |
