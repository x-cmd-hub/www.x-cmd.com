---
url: /ko/mod/claude/minimax.md
---
# x claude minimax

claude-code를 실행하고 MiniMax 모델에 연결합니다.


::: tip
`x minimax --cfg apikey="<your api key>"`로 API 키를 설정하여 claude-code가 MiniMax 모델에 올바르게 접근하도록 합니다.
:::


## 예시

MiniMax의 API 키는 대화형으로 설정됩니다. 이 설정은 claude 모듈에서 사용되며 동시에 codex를 포함한 다양한 대규모 언어 모델(LLM) 애플리케이션 모듈에도 적용됩니다.

```sh
x minimax init
```

명령 한 번으로 MiniMax의 API 키를 바로 설정할 수 있습니다. 이 설정은 claude 모듈에서 사용되며, codex를 포함한 여러 LLM 애플리케이션 모듈로도 확장됩니다.

```sh
x minimax --cfg codingplan_apikey="<your api key>"
```

claude-code를 실행하고 MiniMax 모델에 연결합니다.

```sh
x claude mm
```

## 사용법

```sh
x claude minimax|mm
```