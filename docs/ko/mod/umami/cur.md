---
url: /ko/mod/umami/cur.md
---
# x umami cur

현재 세션을 관리하기 위한 Umami 모듈 설정

## 사용법

```sh
x umami cur|--cur [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x umami cur clear](#x-umami-cur-clear) | 현재 세션에서 설정한 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌립니다 |
| [x umami cur ls](#x-umami-cur-ls) | 세션의 모든 현재 값 나열 |


### x umami cur clear

현재 세션에서 설정한 모든 기본값을 지우고 설정 레코드의 기본값으로 되돌립니다


- **예시**:

현재 세션의 모든 설정을 지우기

```sh
x umami cur clear
```

- **사용법**:

```sh
x umami cur|--cur clear
```

### x umami cur ls

세션의 모든 현재 값 나열


- **예시**:

현재 세션 설정 보기

```sh
x umami cur ls
```

- **사용법**:

```sh
x umami cur|--cur ls
```