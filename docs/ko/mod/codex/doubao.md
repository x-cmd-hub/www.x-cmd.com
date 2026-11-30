---
url: /ko/mod/codex/doubao.md
---
# x codex doubao

codex를 시작하고 doubao 모델에 연결합니다.


::: tip
기본적으로 `x doubao` 모듈을 사용하여 모델과 Coding Plan API 키를 구성합니다. `x doubao init`을 실행하면 모델을 전환하거나 API 키를 다시 구성할 수 있습니다.
:::

::: tip
또는 `export DOUBAO_API_KEY="<your api key>"`를 사용하여 Doubao Coding Plan API 키를 구성하면 codex가 doubao 모델에 올바르게 접근할 수 있습니다.
:::


## 예시

doubao의 Coding Plan API 키는 대화형으로 설정됩니다. 이 설정은 codex 모듈에서 사용되며 동시에 doubao, claude 등 다양한 대규모 언어 모델(LLM) 애플리케이션 모듈에도 적용됩니다.

```sh
x doubao init
```

단 한 번의 명령으로 doubao의 Coding Plan API 키를 직접 설정할 수 있습니다. 이 설정은 codex 모듈에서 사용되며 doubao, claude 등 다른 대규모 언어 모델(LLM) 애플리케이션 모듈에도 적용됩니다.

```sh
x doubao --cfg codingapikey="<your api key>"
```

codex를 시작하고 doubao 모델에 연결합니다.

```sh
x codex doubao
```

## 사용법

```sh
x codex doubao
```