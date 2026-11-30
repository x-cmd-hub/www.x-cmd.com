---
url: /ko/mod/abox/restart.md
---
# x abox restart

지정된 abox 컨테이너 재시작


::: tip
컨테이너 이름을 지정하지 않으면 기본값으로 "abox-0"이라는 이름의 컨테이너를 재시작합니다.
:::


## 예시

기본 컨테이너 abox-0 재시작

```sh
x abox restart
```

mybox라는 이름의 컨테이너 재시작

```sh
x abox restart mybox
```

## 사용법

```sh
x abox restart <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 컨테이너 이름 (선택 사항, 기본값 abox-0) |
