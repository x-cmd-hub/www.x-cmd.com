---
url: /ko/mod/openai/--cfg.md
---
# x openai --cfg

API 키, 기본 프록시 등 설정 항목 관리


::: info
- apikey: OpenAI API 키 설정
- model: OpenAI 모델 설정
- maxtoken: GPT의 최대 토큰 수 설정(선택 사항)
- proxy: API 요청의 네트워크 프록시 설정
:::


## 예시

기본 모델을 gpt-5.1로 설정합니다.

```sh
x openai --cfg model="gpt-5.1"
```

openai 모듈의 현재 설정을 출력합니다.

```sh
x openai --cfg cat
```

## 사용법

```sh
x openai --cfg [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `maxtoken=` &#124; `endpoint=` |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x openai --cfg clear](#x-openai-cfg-clear) | 현재 세션의 모든 기본 설정을 지우고 설정 레코드의 기본값으로 되돌립니다 |
| [x openai --cfg cat](#x-openai-cfg-cat) | 세션의 현재 값을 모두 나열합니다 |


### x openai --cfg clear

현재 세션의 모든 기본 설정을 지우고 설정 레코드의 기본값으로 되돌립니다


- **사용법**:

```sh
x openai --cfg clear
```

### x openai --cfg cat

세션의 현재 값을 모두 나열합니다


- **사용법**:

```sh
x openai --cfg cat
```