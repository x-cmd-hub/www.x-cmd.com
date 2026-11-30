---
url: /ko/mod/claude/siliconflow.md
---
# x claude siliconflow

claude-code를 실행하고 SiliconCloud API 모델에 연결합니다.


::: tip
`x siliconflow --cfg apikey="<your api key>"`로 API 키를 설정하여 claude-code가 SiliconCloud API 모델에 올바르게 접근하도록 합니다.
:::


## 예시

siliconflow의 API 키는 대화형으로 설정됩니다. 이 설정은 claude 모듈에서 사용되며 동시에 siliconflow와 codex를 포함한 다양한 대규모 언어 모델(LLM) 애플리케이션 모듈에도 적용됩니다.

```sh
x siliconflow init
```

명령 한 번으로 siliconflow의 API 키를 바로 설정할 수 있습니다. 이 설정은 claude 모듈에서 사용되며, siliconflow와 codex를 포함한 여러 LLM 애플리케이션 모듈로도 확장됩니다.

```sh
x siliconflow --cfg apikey="<your api key>"
```

claude-code를 실행하고 SiliconCloud API 모델에 연결합니다.

```sh
x claude sili
```

## 사용법

```sh
x claude siliconflow|sili
```