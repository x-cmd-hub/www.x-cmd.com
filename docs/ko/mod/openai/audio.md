---
url: /ko/mod/openai/audio.md
---
# x openai audio

음성을 텍스트로 변환하고 텍스트를 음성으로 변환

## 예시

텍스트를 음성으로 변환

```sh
x openai audio generate --input "hello x-cmd" --model tts-1 --voice alloy
```

whisper-1 모델로 음성을 인식하고 영어로 번역

```sh
x openai audio translate --model whisper-1 test.mp3
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x openai audio generate](#x-openai-audio-generate) | 텍스트를 음성으로 변환 |
| [x openai audio transcribe](#x-openai-audio-transcribe) | 오디오를 입력 언어로 전사하기 |
| [x openai audio translate](#x-openai-audio-translate) | 오디오를 영어로 번역하기 |


### x openai audio generate

텍스트를 음성으로 변환


- **사용법**:

```sh
x openai audio generate
```

### x openai audio transcribe

오디오를 입력 언어로 전사하기


- **사용법**:

```sh
x openai audio transcribe <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 전사할 오디오 파일 경로 |


### x openai audio translate

오디오를 영어로 번역하기


- **사용법**:

```sh
x openai audio translate <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 번역할 오디오 파일 경로 |
