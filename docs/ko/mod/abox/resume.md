---
url: /ko/mod/abox/resume.md
---
# x abox resume

지정된 abox 컨테이너 재개


::: tip 일시 중지된 컨테이너를 재개하고 프로세스를 계속 실행합니다.
컨테이너 이름을 지정하지 않으면 기본값으로 "abox-0"이라는 이름의 컨테이너를 재개합니다.
:::


## 예시

기본 컨테이너 재개

```sh
x abox resume
```

mybox라는 이름의 컨테이너 재개

```sh
x abox resume mybox
```

## 사용법

```sh
x abox resume <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 컨테이너 이름 (선택 사항, 기본값 abox-0) |
