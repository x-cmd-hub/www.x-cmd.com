---
url: /pt-br/mod/whisper/livekit.md
---
# x whisper livekit

Reconhecimento de voz em tempo real com o WhisperLiveKit

## Exemplo

Iniciar o servidor WhisperLiveKit (modelo base padrão)

```sh
x whisper livekit
```

Baixar o modelo automaticamente e iniciar o servidor (padrão: base)

```sh
x whisper livekit run
```

Baixar automaticamente o modelo medium com diarização de falantes e chinês

```sh
x whisper livekit run --model medium --diarization --language zh
```

Transcrever um arquivo de áudio (sem necessidade de servidor)

```sh
x whisper livekit transcribe meeting.wav
```

Gerar legendas no formato srt

```sh
x whisper livekit transcribe --format srt podcast.mp3 -o podcast.srt
```

## Uso

```sh
x whisper livekit|lk [OPTIONS] [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Arquivo de áudio (opcional) |


## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--with` |  | Dependências adicionais, como mlx-whisper, voxtral-mlx, translation |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `-m`, `--model` | Modelo Whisper a usar (tiny, base, small, medium, large, large-v2, large-v3) |
| `--diarization` | Ativar a diarização de falantes |
| `-l`, `--language` | Código de idioma (por exemplo, en, zh, ja) |
| `--backend` | Backend a usar (simulstreaming, faster-whisper) |
| `--port` | Porta do servidor (padrão 8000) |
