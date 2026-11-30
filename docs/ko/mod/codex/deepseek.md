---
url: /ko/mod/codex/deepseek.md
---
# x codex deepseek

codex를 시작하고 DeepSeek 모델에 연결합니다.


::: tip
기본적으로 `x deepseek` 모듈을 사용하여 모델과 API 키를 구성합니다. `x deepseek init`을 실행하면 모델을 전환하거나 API 키를 다시 구성할 수 있습니다.
:::

::: tip
Codex는 v0.80.0+부터 chat/completions API를 더 이상 지원하지 않으며 responses API만 지원합니다. responses API를 지원하지 않는 모델을 계속 사용하려면 `x env use codex=v0.80.0`을 실행해 다운그레이드하세요.
:::


## 예시

deepseek의 API 키는 대화형으로 설정됩니다. 이 설정은 codex 모듈에서 사용되며 동시에 deepseek, claude 등 다양한 대규모 언어 모델(LLM) 애플리케이션 모듈에도 적용됩니다.

```sh
x deepseek init
```

단 한 번의 명령으로 DeepSeek의 API 키를 직접 설정할 수 있습니다. 이 설정은 codex 모듈에서 사용되며 DeepSeek, claude 등 다른 대규모 언어 모델(LLM) 애플리케이션 모듈에도 적용됩니다.

```sh
x deepseek --cfg apikey="<your api key>"
```

codex를 시작하고 DeepSeek 모델에 연결합니다.

```sh
x codex ds
```

## 사용법

```sh
x codex deepseek|ds
```