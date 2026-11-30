---
url: /ko/mod/whisper.md
---
# x whisper

로컬 AI 음성 인식. whisper.cpp에 대한 자세한 내용은 https://github.com/ggerganov/whisper.cpp 를 방문하세요


::: tip
- 처음 사용하는 경우 whisper.cpp가 자동으로 다운로드됩니다.
:::


## 예시

대화형으로 모델을 선택하고 오디오 파일을 텍스트로 인식합니다

```sh
x whisper <audio file>
```

음성 인식에 medium 모델 사용

```sh
x whisper -m medium -f <audio file>
```

결과를 test.srt 자막 파일에 저장

```sh
x whisper dictate --srt -o test <audio file>
```

srt 자막을 동영상에 내보내기

```sh
x whisper merge <srt file> <video file>
```

WhisperLiveKit 서버 시작 (기본 base 모델)

```sh
x whisper livekit
```

medium 모델을 화자 분리와 함께 자동 가져오고 중국어로 인식

```sh
x whisper livekit run --model medium --diarization --language zh
```

오디오 파일 전사 (서버 불필요)

```sh
x whisper livekit transcribe meeting.wav
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x whisper dictate](/ko/mod/whisper/dictate.md) | 음성을 텍스트로 변환 |
| [x whisper model](/ko/mod/whisper/model.md) | 로컬 모델 관리 |
| [x whisper merge](/ko/mod/whisper/merge.md) | 자막을 동영상에 내보내기 |
| [x whisper livekit](/ko/mod/whisper/livekit.md) | WhisperLiveKit을 이용한 실시간 음성 인식 |
