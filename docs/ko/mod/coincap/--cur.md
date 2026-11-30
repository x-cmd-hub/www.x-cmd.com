---
url: /ko/mod/coincap/--cur.md
---
# x coincap --cur

현재 세션 기본값 관리


::: info
- apikey: CoinCap API 키 설정
- proxy: API 요청을 위한 네트워크 프록시 설정
:::


## 사용법

```sh
x coincap --cur [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `proxy=` |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x coincap --cur clear](#x-coincap-cur-clear) | 현재 세션에서 설정한 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌립니다 |


### x coincap --cur clear

현재 세션에서 설정한 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌립니다


- **사용법**:

```sh
x coincap --cur clear
```