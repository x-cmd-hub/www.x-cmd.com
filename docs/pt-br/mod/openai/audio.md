---
url: /pt-br/mod/openai/audio.md
---
# x openai audio

Converter fala em texto e texto em fala

## Exemplo

Texto para fala

```sh
x openai audio generate --input "hello x-cmd" --model tts-1 --voice alloy
```

Reconheça a fala e traduza para inglês usando o modelo whisper-1

```sh
x openai audio translate --model whisper-1 test.mp3
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x openai audio generate](#x-openai-audio-generate) | Conversão de texto em voz |
| [x openai audio transcribe](#x-openai-audio-transcribe) | Transcrever o áudio para o idioma de entrada |
| [x openai audio translate](#x-openai-audio-translate) | Traduzir o áudio para inglês |


### x openai audio generate

Conversão de texto em voz


- **Uso**:

```sh
x openai audio generate
```

### x openai audio transcribe

Transcrever o áudio para o idioma de entrada


- **Uso**:

```sh
x openai audio transcribe <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O caminho do arquivo de áudio a transcrever |


### x openai audio translate

Traduzir o áudio para inglês


- **Uso**:

```sh
x openai audio translate <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O caminho do arquivo de áudio a traduzir |
