---
url: /pt-pt/mod/openai/audio.md
---
# x openai audio

Converter fala em texto e texto em fala

## Exemplos

Texto para fala

```sh
x openai audio generate --input "hello x-cmd" --model tts-1 --voice alloy
```

Reconhece a fala e traduz para inglês com o modelo whisper-1

```sh
x openai audio translate --model whisper-1 test.mp3
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x openai audio generate](#x-openai-audio-generate) | Conversão de texto em voz |
| [x openai audio transcribe](#x-openai-audio-transcribe) | Transcrever o áudio para o idioma de entrada |
| [x openai audio translate](#x-openai-audio-translate) | Traduzir o áudio para inglês |


### x openai audio generate

Conversão de texto em voz


- **Utilização**:

```sh
x openai audio generate
```

### x openai audio transcribe

Transcrever o áudio para o idioma de entrada


- **Utilização**:

```sh
x openai audio transcribe <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O caminho do ficheiro de áudio a transcrever |


### x openai audio translate

Traduzir o áudio para inglês


- **Utilização**:

```sh
x openai audio translate <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O caminho do ficheiro de áudio a traduzir |
