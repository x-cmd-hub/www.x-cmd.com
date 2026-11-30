---
url: /es/mod/whisper.md
---
# x whisper

Reconocimiento de voz local con IA. Para obtener más información sobre whisper.cpp, visite https://github.com/ggerganov/whisper.cpp


::: tip
- Los usuarios nuevos descargarán whisper.cpp automáticamente.
:::


## Ejemplos

Seleccione el modelo de forma interactiva y reconozca el archivo de audio como texto

```sh
x whisper <audio file>
```

Usar el modelo medium para el reconocimiento de voz

```sh
x whisper -m medium -f <audio file>
```

Guardar los resultados en el archivo de subtítulos test.srt

```sh
x whisper dictate --srt -o test <audio file>
```

Incrustar subtítulos srt en su vídeo

```sh
x whisper merge <srt file> <video file>
```

Iniciar el servidor WhisperLiveKit (modelo base por defecto)

```sh
x whisper livekit
```

Descargar automáticamente el modelo medium con diarización de hablantes y chino

```sh
x whisper livekit run --model medium --diarization --language zh
```

Transcribir un archivo de audio (no requiere servidor)

```sh
x whisper livekit transcribe meeting.wav
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x whisper dictate](/es/mod/whisper/dictate.md) | Voz a texto |
| [x whisper model](/es/mod/whisper/model.md) | Gestionar los modelos locales |
| [x whisper merge](/es/mod/whisper/merge.md) | Incrustar subtítulos en su vídeo |
| [x whisper livekit](/es/mod/whisper/livekit.md) | Reconocimiento de voz en tiempo real con WhisperLiveKit |
