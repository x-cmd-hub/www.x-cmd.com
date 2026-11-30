---
url: /de/mod/openai/audio.md
---
# x openai audio

Sprache in Text und Text in Sprache umwandeln

## Beispiele

Text zu Sprache

```sh
x openai audio generate --input "hello x-cmd" --model tts-1 --voice alloy
```

Sprache mit dem Modell whisper-1 erkennen und ins Englische übersetzen

```sh
x openai audio translate --model whisper-1 test.mp3
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x openai audio generate](#x-openai-audio-generate) | Sprachausgabe aus Text |
| [x openai audio transcribe](#x-openai-audio-transcribe) | Audio in die Eingabesprache transkribieren |
| [x openai audio translate](#x-openai-audio-translate) | Audio ins Englische übersetzen |


### x openai audio generate

Sprachausgabe aus Text


- **Verwendung**:

```sh
x openai audio generate
```

### x openai audio transcribe

Audio in die Eingabesprache transkribieren


- **Verwendung**:

```sh
x openai audio transcribe <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Pfad der Audiodatei, die transkribiert werden soll |


### x openai audio translate

Audio ins Englische übersetzen


- **Verwendung**:

```sh
x openai audio translate <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Pfad der zu übersetzenden Audiodatei |
