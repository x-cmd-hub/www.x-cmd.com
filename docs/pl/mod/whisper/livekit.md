---
url: /pl/mod/whisper/livekit.md
---
# x whisper livekit

Rozpoznawanie mowy w czasie rzeczywistym z WhisperLiveKit

## Przykłady

Uruchom serwer WhisperLiveKit (domyślny model base)

```sh
x whisper livekit
```

Automatycznie pobierz model i uruchom serwer (domyślnie: base)

```sh
x whisper livekit run
```

Automatycznie pobierz model medium z diarzącją mówców i językiem chińskim

```sh
x whisper livekit run --model medium --diarization --language zh
```

Transkrybuj plik audio (bez potrzeby serwera)

```sh
x whisper livekit transcribe meeting.wav
```

Wygeneruj napisy w formacie srt

```sh
x whisper livekit transcribe --format srt podcast.mp3 -o podcast.srt
```

## Użycie

```sh
x whisper livekit|lk [OPTIONS] [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Plik audio (opcjonalnie) |


## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--with` |  | Dodatkowe zależności, takie jak mlx-whisper, voxtral-mlx, translation |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `-m`, `--model` | Model Whisper, którego użyć (tiny, base, small, medium, large, large-v2, large-v3) |
| `--diarization` | Włącz diarzącję mówców |
| `-l`, `--language` | Kod języka (np. en, zh, ja) |
| `--backend` | Używany backend (simulstreaming, faster-whisper) |
| `--port` | Port serwera (domyślnie 8000) |
