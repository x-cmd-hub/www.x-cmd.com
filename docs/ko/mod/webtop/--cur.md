---
url: /ko/mod/webtop/--cur.md
---
# x webtop --cur

현재 세션을 관리하는 webtop 설정

## 예시

현재 세션에서 webtop 컨테이너를 사용하도록 설정할 때 기본적으로 Ubuntu 시스템 환경을 사용

```sh
x webtop --cur os=ubuntu
```

세션의 모든 현재 값 나열

```sh
x webtop --cur ls
```

## 사용법

```sh
x webtop --cur|cur [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `os=` &#124; `desktop=` &#124; `timezone=` &#124; `locale=` &#124; `user=` ... |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x webtop --cur clear](#x-webtop-cur-clear) | 현재 세션에서 설정된 모든 기본값을 지우고 구성 레코드의 기본값을 복원 |
| [x webtop --cur ls](#x-webtop-cur-ls) | 세션의 모든 현재 값 나열 |


### x webtop --cur clear

현재 세션에서 설정된 모든 기본값을 지우고 구성 레코드의 기본값을 복원


- **사용법**:

```sh
x webtop --cur|cur clear
```

### x webtop --cur ls

세션의 모든 현재 값 나열


- **사용법**:

```sh
x webtop --cur|cur ls
```