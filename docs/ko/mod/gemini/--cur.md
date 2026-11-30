---
url: /ko/mod/gemini/--cur.md
---
# x gemini --cur

현재 세션 기본값 관리


::: info
- apikey: gemini 키의 API 키 설정
- model: Gemini AI 모델 설정
- endpoint: 엔드포인트 설정(필수 아님)
- proxy: API 요청에 대한 네트워크 프록시 설정
:::


## 사용법

```sh
x gemini --cur [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `endpoint=` |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gemini --cur clear](#x-gemini-cur-clear) | 현재 세션에서 설정한 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌립니다 |


### x gemini --cur clear

현재 세션에서 설정한 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌립니다


- **사용법**:

```sh
x gemini --cur clear
```