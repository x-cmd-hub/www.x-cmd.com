---
url: /ko/mod/abox/login.md
---
# x abox login

컨테이너에 로그인 (bash 시작)


::: tip 컨테이너 안에서 bash 셸을 시작해 직접 조작합니다.
컨테이너 이름을 지정하지 않으면 기본값으로 "abox-0"이라는 이름의 컨테이너에 로그인합니다.
:::


## 예시

기본 컨테이너에 로그인

```sh
x abox login
```

mybox라는 이름의 컨테이너에 로그인

```sh
x abox login mybox
```

## 사용법

```sh
x abox login <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 컨테이너 이름 (선택 사항, 기본값 abox-0) |
