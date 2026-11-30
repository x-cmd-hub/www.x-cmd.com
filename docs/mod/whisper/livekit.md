---
url: /mod/whisper/livekit.md
---
# x whisper livekit

Real-time speech-to-text with WhisperLiveKit

## Examples

Start WhisperLiveKit server (default base model)

```sh
x whisper livekit
```

Auto-pull model and start server (default: base)

```sh
x whisper livekit run
```

Auto-pull medium model with speaker diarization and Chinese

```sh
x whisper livekit run --model medium --diarization --language zh
```

Transcribe an audio file (no server needed)

```sh
x whisper livekit transcribe meeting.wav
```

Generate subtitles in srt format

```sh
x whisper livekit transcribe --format srt podcast.mp3 -o podcast.srt
```

## Usage

```sh
x whisper livekit|lk [OPTIONS] [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | audio file (optional) |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--with` |  | Additional dependencies, such as mlx-whisper, voxtral-mlx, translation |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-m`, `--model` | Whisper model to use (tiny, base, small, medium, large, large-v2, large-v3) |
| `--diarization` | Enable speaker diarization |
| `-l`, `--language` | Language code (e.g., en, zh, ja) |
| `--backend` | Backend to use (simulstreaming, faster-whisper) |
| `--port` | Server port (default 8000) |
