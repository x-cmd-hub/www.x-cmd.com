---
url: /pl/mod/openai/audio.md
---
# x openai audio

Konwertuj mowę na tekst i tekst na mowę

## Przykłady

Zamiana tekstu na mowę

```sh
x openai audio generate --input "hello x-cmd" --model tts-1 --voice alloy
```

Rozpoznaj mowę i przetłumacz ją na angielski za pomocą modelu whisper-1

```sh
x openai audio translate --model whisper-1 test.mp3
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x openai audio generate](#x-openai-audio-generate) | Konwersja tekstu na mowę |
| [x openai audio transcribe](#x-openai-audio-transcribe) | Transkrybuj dźwięk na język wejścia |
| [x openai audio translate](#x-openai-audio-translate) | Przetłumacz dźwięk na angielski |


### x openai audio generate

Konwersja tekstu na mowę


- **Użycie**:

```sh
x openai audio generate
```

### x openai audio transcribe

Transkrybuj dźwięk na język wejścia


- **Użycie**:

```sh
x openai audio transcribe <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka do pliku dźwiękowego do transkrypcji |


### x openai audio translate

Przetłumacz dźwięk na angielski


- **Użycie**:

```sh
x openai audio translate <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka do pliku dźwiękowego do tłumaczenia |
