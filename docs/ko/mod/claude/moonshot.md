---
url: /ko/mod/claude/moonshot.md
---
# x claude moonshot

claude-code를 시작하고 Moonshot AI 모델에 연결합니다.


::: tip
`x moonshot --cfg apikey="<your api key>"` 로 API 키를 설정하여 claude-code가 Moonshot AI 모델에 올바르게 접근하도록 하세요
:::


## 예시

Moonshot의 api key는 대화형으로 설정됩니다. 이 설정은 claude 모듈에서 사용되며 moonshot, codex를 포함한 다양한 Large Language Model (LLM) 애플리케이션 모듈에도 동시에 적용됩니다.

```sh
x moonshot init
```

한 번의 명령으로 Moonshot의 API 키를 바로 설정할 수 있습니다. 이 설정은 claude 모듈에서 사용되며 moonshot, codex 등 다른 LLM 애플리케이션 모듈로도 확장됩니다.

```sh
x moonshot --cfg apikey="<your api key>"
```

claude-code를 시작하고 Moonshot AI 모델에 연결합니다.

```sh
x claude moonshot
```

## 사용법

```sh
x claude moonshot
```