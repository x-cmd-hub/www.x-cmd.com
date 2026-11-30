---
url: /de/mod/whisper/livekit.md
---
# x whisper livekit

Echtzeit-Spracherkennung mit WhisperLiveKit

## Beispiele

WhisperLiveKit-Server starten (Standardmodell base)

```sh
x whisper livekit
```

Modell automatisch laden und Server starten (Standard: base)

```sh
x whisper livekit run
```

medium-Modell automatisch laden, mit Sprechertrennung und Chinesisch

```sh
x whisper livekit run --model medium --diarization --language zh
```

Audiodatei transkribieren (kein Server erforderlich)

```sh
x whisper livekit transcribe meeting.wav
```

Untertitel im srt-Format erzeugen

```sh
x whisper livekit transcribe --format srt podcast.mp3 -o podcast.srt
```

## Verwendung

```sh
x whisper livekit|lk [OPTIONS] [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Audiodatei (optional) |


## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--with` |  | Zusätzliche Abhängigkeiten wie mlx-whisper, voxtral-mlx, translation |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-m`, `--model` | Zu verwendendes Whisper-Modell (tiny, base, small, medium, large, large-v2, large-v3) |
| `--diarization` | Sprechertrennung aktivieren |
| `-l`, `--language` | Sprachcode (z. B. en, zh, ja) |
| `--backend` | Zu verwendendes Backend (simulstreaming, faster-whisper) |
| `--port` | Serverport (Standard 8000) |
