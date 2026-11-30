---
url: /ko/mod/claude/openrouter.md
---
# x claude openrouter

claude-code를 실행하고 OpenRouter를 통해 AI 모델에 접속


::: tip
`x openrouter --cfg apikey="<your api key>"` 명령으로 API 키를 설정하여 claude-code가 OpenRouter를 통해 AI 모델에 접근하도록 합니다
:::


## 예시

대화형으로 OpenRouter API 키를 설정한다. 이 설정은 claude 모듈에서 사용되며 openrouter와 codex 같은 다른 LLM 관련 모듈과 공유된다

```sh
x openrouter init
```

한 번의 명령으로 OpenRouter api key를 설정합니다. 이 설정은 claude 모듈에서 사용되며 openrouter, codex 등 다른 LLM 관련 모듈과 공유됩니다

```sh
x openrouter --cfg apikey="<your api key>"
```

OpenRouter를 통해 AI 모델을 사용하는 claude-code 실행

```sh
x claude or
```

## 사용법

```sh
x claude openrouter|or
```