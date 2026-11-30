---
url: /mod/whisper.md
---
# x whisper

Local AI speech recognition. For more information about whisper.cpp, please visit https://github.com/ggerganov/whisper.cpp


::: tip
- First-time users will automatically download whisper.cpp.
:::


## Examples

Interactively select the model and recognize the audio file as text

```sh
x whisper <audio file>
```

Use the medium model for audio recognition

```sh
x whisper -m medium -f <audio file>
```

Save the results to a test.srt subtitle file

```sh
x whisper dictate --srt -o test <audio file>
```

Merge srt subtitles into your video

```sh
x whisper merge <srt file> <video file>
```

Start WhisperLiveKit server (default base model)

```sh
x whisper livekit
```

Auto-pull medium model with speaker diarization and Chinese

```sh
x whisper livekit run --model medium --diarization --language zh
```

Transcribe an audio file (no server needed)

```sh
x whisper livekit transcribe meeting.wav
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x whisper dictate](/mod/whisper/dictate.md) | Speech to Text |
| [x whisper model](/mod/whisper/model.md) | Manage local models |
| [x whisper merge](/mod/whisper/merge.md) | Merge subtitles into your video |
| [x whisper livekit](/mod/whisper/livekit.md) | Real-time speech-to-text with WhisperLiveKit |
