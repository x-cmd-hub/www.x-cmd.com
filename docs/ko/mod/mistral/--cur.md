---
url: /ko/mod/mistral/--cur.md
---
# x mistral --cur

현재 세션 기본값 관리


::: info
- apikey: mistral 키의 API 키 설정
- model: mistral ai 모델 설정
- endpoint: 엔드포인트 설정, 필수는 아님
- proxy: API 요청을 위한 네트워크 프록시 설정
:::


## 사용법

```sh
x mistral --cur [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mistral --cur clear](#x-mistral-cur-clear) | 현재 세션에 설정된 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌립니다 |
| [x mistral --cur ls](#x-mistral-cur-ls) | 세션의 현재 값을 모두 나열하기 |


### x mistral --cur clear

현재 세션에 설정된 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌립니다


- **사용법**:

```sh
x mistral --cur clear
```

### x mistral --cur ls

세션의 현재 값을 모두 나열하기


- **사용법**:

```sh
x mistral --cur ls
```