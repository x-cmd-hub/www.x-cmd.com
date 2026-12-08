---
url: /pl/mod/whisper.md
---
# x whisper

Lokalne rozpoznawanie mowy z użyciem AI. Więcej informacji o whisper.cpp znajdziesz na https://github.com/ggerganov/whisper.cpp


::: tip
- Przy pierwszym użyciu whisper.cpp zostanie automatycznie pobrany.
:::


## Przykłady

Wybierz model interaktywnie i rozpoznaj plik audio jako tekst

```sh
x whisper <audio file>
```

Użyj modelu medium do rozpoznawania mowy

```sh
x whisper -m medium -f <audio file>
```

Zapisz wyniki w pliku napisów test.srt

```sh
x whisper dictate --srt -o test <audio file>
```

Osadź napisy srt w filmie

```sh
x whisper merge <srt file> <video file>
```

Uruchom serwer WhisperLiveKit (domyślny model base)

```sh
x whisper livekit
```

Automatycznie pobierz model medium z diarzącją mówców i językiem chińskim

```sh
x whisper livekit run --model medium --diarization --language zh
```

Transkrybuj plik audio (bez potrzeby serwera)

```sh
x whisper livekit transcribe meeting.wav
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x whisper dictate](/pl/mod/whisper/dictate.md) | Mowa na tekst |
| [x whisper model](/pl/mod/whisper/model.md) | Zarządzanie modelami lokalnymi |
| [x whisper merge](/pl/mod/whisper/merge.md) | Osadź napisy w filmie |
| [x whisper livekit](/pl/mod/whisper/livekit.md) | Rozpoznawanie mowy w czasie rzeczywistym z WhisperLiveKit |
