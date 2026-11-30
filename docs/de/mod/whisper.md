---
url: /de/mod/whisper.md
---
# x whisper

Lokale KI-Spracherkennung. Weitere Informationen zu whisper.cpp finden Sie unter https://github.com/ggerganov/whisper.cpp


::: tip
- Erstbenutzer laden whisper.cpp automatisch herunter.
:::


## Beispiele

Wählen Sie das Modell interaktiv aus und erkennen Sie die Audiodatei als Text

```sh
x whisper <audio file>
```

Das medium-Modell für die Spracherkennung verwenden

```sh
x whisper -m medium -f <audio file>
```

Ergebnisse in der Subtiteldatei test.srt speichern

```sh
x whisper dictate --srt -o test <audio file>
```

srt-Untertitel in Ihr Video einbetten

```sh
x whisper merge <srt file> <video file>
```

WhisperLiveKit-Server starten (Standardmodell base)

```sh
x whisper livekit
```

medium-Modell automatisch laden, mit Sprechertrennung und Chinesisch

```sh
x whisper livekit run --model medium --diarization --language zh
```

Audiodatei transkribieren (kein Server erforderlich)

```sh
x whisper livekit transcribe meeting.wav
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x whisper dictate](/de/mod/whisper/dictate.md) | Sprache in Text |
| [x whisper model](/de/mod/whisper/model.md) | Lokale Modelle verwalten |
| [x whisper merge](/de/mod/whisper/merge.md) | Untertitel in Ihr Video einbetten |
| [x whisper livekit](/de/mod/whisper/livekit.md) | Echtzeit-Spracherkennung mit WhisperLiveKit |
