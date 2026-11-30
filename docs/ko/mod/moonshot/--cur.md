---
url: /ko/mod/moonshot/--cur.md
---
# x moonshot --cur

현재 세션의 기본값 관리


::: info
- apikey: moonshot 키의 API 키 설정
- model: moonshot AI의 모델 설정
- endpoint: 엔드포인트 설정, 필수는 아님
- proxy: API 요청을 위한 네트워크 프록시 설정
:::


## 사용법

```sh
x moonshot --cur [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x moonshot --cur clear](#x-moonshot-cur-clear) | 현재 세션에 설정된 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌립니다 |
| [x moonshot --cur ls](#x-moonshot-cur-ls) | 세션의 모든 현재 값을 나열합니다 |


### x moonshot --cur clear

현재 세션에 설정된 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌립니다


- **사용법**:

```sh
x moonshot --cur clear
```

### x moonshot --cur ls

세션의 모든 현재 값을 나열합니다


- **사용법**:

```sh
x moonshot --cur ls
```