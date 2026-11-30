---
url: /ko/mod/abox/pause.md
---
# x abox pause

지정된 abox 컨테이너 일시 중지


::: tip 컨테이너를 일시 중지하면 정지하지 않고 프로세스가 고정됩니다.
컨테이너 이름을 지정하지 않으면 기본값으로 "abox-0"이라는 이름의 컨테이너를 일시 중지합니다.
:::


## 예시

기본 컨테이너 일시 중지

```sh
x abox pause
```

mybox라는 이름의 컨테이너 일시 중지

```sh
x abox pause mybox
```

## 사용법

```sh
x abox pause <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 컨테이너 이름 (선택 사항, 기본값 abox-0) |
