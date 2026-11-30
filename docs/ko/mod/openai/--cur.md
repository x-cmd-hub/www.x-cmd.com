---
url: /ko/mod/openai/--cur.md
---
# x openai --cur

현재 세션의 기본 값 관리


::: info
- apikey: GPT API 키 설정
- model: GPT 모델 설정
- maxtoken: GPT의 최대 토큰 수 설정
- proxy: API 요청의 네트워크 프록시 설정
:::


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x openai --cur set](#x-openai-cur-set) | OpenAI 설정 지정 |


### x openai --cur set

OpenAI 설정 지정


- **사용법**:

```sh
x openai --cur set [SUB_COMMAND] <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `maxtoken=` &#124; `endpoint=` |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x openai --cur set apikey=](#x-openai-cur-set-apikey) | API 키 |
| [x openai --cur set model=](#x-openai-cur-set-model) | 모델 선택 |
| [x openai --cur set proxy=](#x-openai-cur-set-proxy) | 프록시 설정 |
| [x openai --cur set maxtoken=](#x-openai-cur-set-maxtoken) | 최대 토큰 수 설정(선택 사항) |
| [x openai --cur set endpoint=](#x-openai-cur-set-endpoint) | 엔드포인트 설정 |


### x openai --cur set apikey=

API 키


- **사용법**:

```sh
x openai --cur set apikey=
```

### x openai --cur set model=

모델 선택


- **사용법**:

```sh
x openai --cur set model=
```

### x openai --cur set proxy=

프록시 설정


- **사용법**:

```sh
x openai --cur set proxy=
```

### x openai --cur set maxtoken=

최대 토큰 수 설정(선택 사항)


- **사용법**:

```sh
x openai --cur set maxtoken=
```

### x openai --cur set endpoint=

엔드포인트 설정


- **사용법**:

```sh
x openai --cur set endpoint=
```