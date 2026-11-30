---
url: /es/mod/openai/audio.md
---
# x openai audio

Convertir voz en texto y texto en voz

## Ejemplos

Texto a voz

```sh
x openai audio generate --input "hello x-cmd" --model tts-1 --voice alloy
```

Reconoce la voz y tradúcela al inglés usando el modelo whisper-1

```sh
x openai audio translate --model whisper-1 test.mp3
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x openai audio generate](#x-openai-audio-generate) | Conversión de texto a voz |
| [x openai audio transcribe](#x-openai-audio-transcribe) | Transcribir el audio al idioma de entrada |
| [x openai audio translate](#x-openai-audio-translate) | Traducir el audio al inglés |


### x openai audio generate

Conversión de texto a voz


- **Uso**:

```sh
x openai audio generate
```

### x openai audio transcribe

Transcribir el audio al idioma de entrada


- **Uso**:

```sh
x openai audio transcribe <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | La ruta del archivo de audio que se va a transcribir |


### x openai audio translate

Traducir el audio al inglés


- **Uso**:

```sh
x openai audio translate <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | La ruta del archivo de audio que se va a traducir |
