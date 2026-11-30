---
url: /ko/mod/gemini/--cfg.md
---
# x gemini --cfg

apikey 등 설정 항목 관리


::: info
- apikey: gemini 키의 API 키 설정
- model: Gemini AI 모델 설정
- temperature: Gemini AI 텍스트 생성의 무작위성 설정
- proxy: API 요청에 대한 네트워크 프록시 설정
:::


## 예시

기본 모델을 gemini-3-pro-preview로 설정합니다

```sh
x gemini --cfg model="gemini-3-pro-preview"
```

gemini 모듈의 현재 설정을 출력합니다

```sh
x gemini --cfg cat
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gemini --cfg cat](#x-gemini-cfg-cat) | 설정 항목 출력 |
| [x gemini --cfg apikey=](#x-gemini-cfg-apikey) | apikey |
| [x gemini --cfg model=](#x-gemini-cfg-model) | 모델 선택 |
| [x gemini --cfg proxy=](#x-gemini-cfg-proxy) | 프록시 설정 |
| [x gemini --cfg endpoint=](#x-gemini-cfg-endpoint) | API 엔드포인트. [기본값: https://generativelanguage.googleapis.com] |
| [x gemini --cfg set](#x-gemini-cfg-set) | gemini 설정 |
| [x gemini --cfg rm](#x-gemini-cfg-rm) | 지정된 설정 항목 제거 |


### x gemini --cfg cat

설정 항목 출력


- **사용법**:

```sh
x gemini --cfg cat
```

### x gemini --cfg apikey=

apikey


- **사용법**:

```sh
x gemini --cfg apikey=
```

### x gemini --cfg model=

모델 선택


- **사용법**:

```sh
x gemini --cfg model=
```

### x gemini --cfg proxy=

프록시 설정


- **사용법**:

```sh
x gemini --cfg proxy=
```

### x gemini --cfg endpoint=

API 엔드포인트. [기본값: https://generativelanguage.googleapis.com]


- **사용법**:

```sh
x gemini --cfg endpoint=
```

### x gemini --cfg set

gemini 설정


- **사용법**:

```sh
x gemini --cfg set [SUB_COMMAND] <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy` &#124; `endpoint=` |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gemini --cfg set apikey=](#x-gemini-cfg-set-apikey) | 개인 액세스 토큰 |
| [x gemini --cfg set model=](#x-gemini-cfg-set-model) | 모델 선택 |
| [x gemini --cfg set proxy=](#x-gemini-cfg-set-proxy) | 프록시 설정 |
| [x gemini --cfg set endpoint=](#x-gemini-cfg-set-endpoint) | API 엔드포인트. [기본값: https://generativelanguage.googleapis.com] |


### x gemini --cfg set apikey=

개인 액세스 토큰


- **사용법**:

```sh
x gemini --cfg set apikey=
```

### x gemini --cfg set model=

모델 선택


- **사용법**:

```sh
x gemini --cfg set model=
```

### x gemini --cfg set proxy=

프록시 설정


- **사용법**:

```sh
x gemini --cfg set proxy=
```

### x gemini --cfg set endpoint=

API 엔드포인트. [기본값: https://generativelanguage.googleapis.com]


- **사용법**:

```sh
x gemini --cfg set endpoint=
```

### x gemini --cfg rm

지정된 설정 항목 제거


- **사용법**:

```sh
x gemini --cfg rm
```