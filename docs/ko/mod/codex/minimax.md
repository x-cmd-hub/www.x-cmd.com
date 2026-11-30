---
url: /ko/mod/codex/minimax.md
---
# x codex minimax

codex를 시작하고 MiniMax 모델에 연결합니다.


::: tip
기본적으로 `x minimax` 모듈을 사용하여 모델과 API 키를 구성합니다. `x minimax init`을 실행하면 모델을 전환하거나 API 키를 다시 구성할 수 있습니다.
:::

::: tip
MiniMax Token Plan의 Responses 엔드포인트를 통해 연결합니다. MiniMax Token Plan 구독과 해당 API 키가 필요합니다.
:::


## 예시

MiniMax의 API 키는 대화형으로 설정됩니다. 이 설정은 codex 모듈에서 사용되며 동시에 MiniMax, claude 등 다양한 대규모 언어 모델(LLM) 애플리케이션 모듈에도 적용됩니다.

```sh
x minimax init
```

단 한 번의 명령으로 MiniMax의 API 키를 직접 설정할 수 있습니다. 이 설정은 codex 모듈에서 사용되며 MiniMax, claude 등 다른 대규모 언어 모델(LLM) 애플리케이션 모듈에도 적용됩니다.

```sh
x minimax --cfg apikey="<your api key>"
```

codex를 시작하고 MiniMax 모델에 연결합니다.

```sh
x codex minimax
```

## 사용법

```sh
x codex minimax|mm
```