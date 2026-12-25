---
url: /pt-pt/mod/whisper.md
---
# x whisper

Reconhecimento de voz local com IA. Para mais informações sobre o whisper.cpp, acede a https://github.com/ggerganov/whisper.cpp


::: tip
- Os utilizadores novos descarregarão o whisper.cpp automaticamente.
:::


## Exemplos

Seleciona o modelo interativamente e reconhece o ficheiro de áudio como texto

```sh
x whisper <audio file>
```

Usar o modelo medium para o reconhecimento de voz

```sh
x whisper -m medium -f <audio file>
```

Guardar os resultados no ficheiro de legendas test.srt

```sh
x whisper dictate --srt -o test <audio file>
```

Incorporar legendas srt no teu vídeo

```sh
x whisper merge <srt file> <video file>
```

Iniciar o servidor WhisperLiveKit (modelo base predefinido)

```sh
x whisper livekit
```

Descarregar automaticamente o modelo medium com diarização de falantes e chinês

```sh
x whisper livekit run --model medium --diarization --language zh
```

Transcrever um ficheiro de áudio (sem necessidade de servidor)

```sh
x whisper livekit transcribe meeting.wav
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x whisper dictate](/pt-pt/mod/whisper/dictate.md) | Fala para texto |
| [x whisper model](/pt-pt/mod/whisper/model.md) | Gerir os modelos locais |
| [x whisper merge](/pt-pt/mod/whisper/merge.md) | Incorporar legendas no teu vídeo |
| [x whisper livekit](/pt-pt/mod/whisper/livekit.md) | Reconhecimento de voz em tempo real com o WhisperLiveKit |
