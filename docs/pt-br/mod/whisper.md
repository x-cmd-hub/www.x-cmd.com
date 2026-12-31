---
url: /pt-br/mod/whisper.md
---
# x whisper

Reconhecimento de voz local com IA. Para mais informações sobre o whisper.cpp, acesse https://github.com/ggerganov/whisper.cpp


::: tip
- Usuários novos baixarão o whisper.cpp automaticamente.
:::


## Exemplo

Selecione o modelo interativamente e reconheça o arquivo de áudio como texto

```sh
x whisper <audio file>
```

Usar o modelo medium para o reconhecimento de voz

```sh
x whisper -m medium -f <audio file>
```

Salvar os resultados no arquivo de legendas test.srt

```sh
x whisper dictate --srt -o test <audio file>
```

Incorporar legendas srt no seu vídeo

```sh
x whisper merge <srt file> <video file>
```

Iniciar o servidor WhisperLiveKit (modelo base padrão)

```sh
x whisper livekit
```

Baixar automaticamente o modelo medium com diarização de falantes e chinês

```sh
x whisper livekit run --model medium --diarization --language zh
```

Transcrever um arquivo de áudio (sem necessidade de servidor)

```sh
x whisper livekit transcribe meeting.wav
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x whisper dictate](/pt-br/mod/whisper/dictate.md) | Fala para texto |
| [x whisper model](/pt-br/mod/whisper/model.md) | Gerenciar os modelos locais |
| [x whisper merge](/pt-br/mod/whisper/merge.md) | Incorporar legendas no seu vídeo |
| [x whisper livekit](/pt-br/mod/whisper/livekit.md) | Reconhecimento de voz em tempo real com o WhisperLiveKit |
