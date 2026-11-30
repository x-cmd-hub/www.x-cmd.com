---
url: /ko/mod/webtop/run.md
---
# x webtop run

webtop 이미지로 새 컨테이너를 생성하고 실행하기

## 예시

webtop 이미지로 ubuntu-kde 데스크톱 시스템 컨테이너 생성

```sh
x webtop container run ubuntu-kde
```

ubuntu-kde 컨테이너를 생성하고 컨테이너의 접미사로 007 설정

```sh
x webtop container run --name 007 ubuntu-kde
```

ubuntu-kde 컨테이너를 생성하고 40001 포트를 사용하도록 설정

```sh
x webtop container run -p 40001 ubuntu-kde
```

## 사용법

```sh
x webtop run <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | webtop 이미지 |
