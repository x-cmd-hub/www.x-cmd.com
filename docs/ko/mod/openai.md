---
url: /ko/mod/openai.md
---
# x openai

OpenAI API를 통합하여 ChatGPT 대화, 텍스트 생성, 이미지 생성, 음성 변환 등 강력한 AI 기능을 제공합니다


::: tip
- OpenAI API 키 얻기: https://platform.openai.com/api-keys
- 설정 빠르게 초기화: 대화형 모드에서 `x openai init`를 실행하면 설정이 로컬에 저장됩니다
- API 키 직접 추가: `x openai --cfg apikey=<apikey>` 실행
:::


## 예시

OpenAI를 사용하여 Git 커밋 메시지를 생성합니다

```sh
git diff | @gpt generate a suitable Git commit message that follows the Conventional Commits format
```

OpenAI를 사용해 파일 내용을 중국어로 번역

```sh
@gpt --file ./abstract.en.md --file ./content.en.md "Translate to chinese"
```

파일 내용을 중국어로 번역

```sh
x openai chat request --file ./abstract.en.md --file ./content.en.md "Translate to chinese"
```

강아지 이미지를 생성합니다

```sh
x openai image create --prompt "a dog"
```

텍스트를 음성으로 변환

```sh
x openai audio generate --input "hello x-cmd" --model tts-1 --voice alloy
```
## 소개



openai 모듈은 OpenAI의 모델과 상호작용하기 위해 x-cmd가 개발한 명령줄 도구입니다.

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x openai init](/ko/mod/openai/init.md) | 대화형으로 설정 초기화 |
| [x openai --cfg](/ko/mod/openai/--cfg.md) | API 키, 기본 프록시 등 설정 항목 관리 |
| [x openai --cur](/ko/mod/openai/--cur.md) | 현재 세션의 기본 값 관리 |
| [x openai chat](/ko/mod/openai/chat.md) | OpenAI와 대화 |
| [x openai audio](/ko/mod/openai/audio.md) | 음성을 텍스트로 변환하고 텍스트를 음성으로 변환 |
| [x openai image](/ko/mod/openai/image.md) | 이미지 생성 |
| [x openai finetuning](/ko/mod/openai/finetuning.md) | 파인튜닝 관리 |
| [x openai embedding](/ko/mod/openai/embedding.md) | 텍스트 벡터화 |
| [x openai model](/ko/mod/openai/model.md) | 모델 정보 가져오기 |
