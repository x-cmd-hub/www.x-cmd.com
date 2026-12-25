---
url: /pt-pt/mod/whisper/livekit.md
---
# x whisper livekit

Reconhecimento de voz em tempo real com o WhisperLiveKit

## Exemplos

Iniciar o servidor WhisperLiveKit (modelo base predefinido)

```sh
x whisper livekit
```

Descarregar o modelo automaticamente e iniciar o servidor (predefinição: base)

```sh
x whisper livekit run
```

Descarregar automaticamente o modelo medium com diarização de falantes e chinês

```sh
x whisper livekit run --model medium --diarization --language zh
```

Transcrever um ficheiro de áudio (sem necessidade de servidor)

```sh
x whisper livekit transcribe meeting.wav
```

Gerar legendas no formato srt

```sh
x whisper livekit transcribe --format srt podcast.mp3 -o podcast.srt
```

## Utilização

```sh
x whisper livekit|lk [OPTIONS] [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Ficheiro de áudio (opcional) |


## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--with` |  | Dependências adicionais, como mlx-whisper, voxtral-mlx, translation |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-m`, `--model` | Modelo Whisper a usar (tiny, base, small, medium, large, large-v2, large-v3) |
| `--diarization` | Ativar a diarização de falantes |
| `-l`, `--language` | Código de idioma (por exemplo, en, zh, ja) |
| `--backend` | Backend a usar (simulstreaming, faster-whisper) |
| `--port` | Porta do servidor (predefinição 8000) |
