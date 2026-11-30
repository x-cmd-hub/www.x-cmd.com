---
url: /ko/mod/claude/mthreads.md
---
# x claude mthreads

claude-code를 실행하고 MOORE THREADS 모델에 연결합니다.


::: tip
`x mthreads --cfg apikey="<your api key>"` 로 API 키를 설정하면 claude-code가 MOORE THREADS 모델에 정상적으로 접근할 수 있습니다.
:::


## 예시

MOORE THREADS의 API 키는 대화형으로 설정됩니다. 이 설정은 claude 모듈에서 사용되며 동시에 codex를 포함한 다양한 Large Language Model (LLM) 애플리케이션 모듈에도 적용됩니다.

```sh
x mthreads init
```

한 번의 명령으로 MOORE THREADS API 키를 직접 설정할 수 있다. 이 설정은 claude 모듈에서 사용되며 codex를 포함한 여러 다른 LLM 애플리케이션 모듈로도 확장된다

```sh
x mthreads --cfg codingplan_apikey="<your api key>"
```

claude-code를 실행하고 MOORE THREADS 모델에 연결합니다.

```sh
x claude mt
```

## 사용법

```sh
x claude mthreads|mt
```