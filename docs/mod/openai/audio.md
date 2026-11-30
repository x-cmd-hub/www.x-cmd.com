---
url: /mod/openai/audio.md
---
# x openai audio

Convert speech to text and text to speech

## Examples

Text to speech

```sh
x openai audio generate --input "hello x-cmd" --model tts-1 --voice alloy
```

Recognize speech and translate to English using the whisper-1 model

```sh
x openai audio translate --model whisper-1 test.mp3
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x openai audio generate](#x-openai-audio-generate) | Text to speech |
| [x openai audio transcribe](#x-openai-audio-transcribe) | Transcribes audio into the input language |
| [x openai audio translate](#x-openai-audio-translate) | Translates audio into English |


### x openai audio generate

Text to speech


- **Usage**:

```sh
x openai audio generate
```

### x openai audio transcribe

Transcribes audio into the input language


- **Usage**:

```sh
x openai audio transcribe <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The audio file path to transcribes |


### x openai audio translate

Translates audio into English


- **Usage**:

```sh
x openai audio translate <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The audio file path to translate |
