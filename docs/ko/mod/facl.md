---
url: /ko/mod/facl.md
---
# x facl

이 모듈은 파일의 액세스 제어 목록(ACL)을 더 직관적으로 표시하는 방법을 제공합니다

## 예시

현재 경로의 파일 액세스 제어 목록(ACL) 가져오기

```sh
x facl
```

test 파일의 액세스 제어 목록(ACL) 가져오기

```sh
x facl test
```

## 사용법

```sh
x facl [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` |  |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x facl get](/ko/mod/facl/get.md) | 파일 액세스 제어 목록 가져오기 |
| [x facl set](/ko/mod/facl/set.md) | 파일 액세스 제어 목록 설정 |
