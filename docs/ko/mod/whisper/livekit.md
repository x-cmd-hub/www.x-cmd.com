---
url: /ko/mod/whisper/livekit.md
---
# x whisper livekit

WhisperLiveKit을 이용한 실시간 음성 인식

## 예시

WhisperLiveKit 서버 시작 (기본 base 모델)

```sh
x whisper livekit
```

모델을 자동 가져와 서버 시작 (기본값: base)

```sh
x whisper livekit run
```

medium 모델을 화자 분리와 함께 자동 가져오고 중국어로 인식

```sh
x whisper livekit run --model medium --diarization --language zh
```

오디오 파일 전사 (서버 불필요)

```sh
x whisper livekit transcribe meeting.wav
```

srt 형식 자막 생성

```sh
x whisper livekit transcribe --format srt podcast.mp3 -o podcast.srt
```

## 사용법

```sh
x whisper livekit|lk [OPTIONS] [FLAGS] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 오디오 파일(선택 사항) |


## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--with` |  | 추가 종속성(예: mlx-whisper, voxtral-mlx, translation) |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-m`, `--model` | 사용할 Whisper 모델 (tiny, base, small, medium, large, large-v2, large-v3) |
| `--diarization` | 화자 분리 활성화 |
| `-l`, `--language` | 언어 코드(예: en, zh, ja) |
| `--backend` | 사용할 백엔드(simulstreaming, faster-whisper) |
| `--port` | 서버 포트(기본값 8000) |
