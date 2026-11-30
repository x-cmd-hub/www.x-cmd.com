---
url: /ko/mod/man.md
---
# x man

man 페이지를 대화형으로 탐색하고 검색할 수 있는 향상된 man 명령어로, tldr 빠른 참조와 명령줄 설명을 제공합니다

## 예시

예제: fzf를 사용하여 모든 man 페이지를 대화형으로 탐색하기

```sh
x man
```

예제: ssh 명령어의 man 페이지 보기

```sh
x man ssh
```

예제: ssh의 tldr 빠른 참조 보기

```sh
x man :ssh
```

예제: 'disk'가 포함된 man 페이지 검색하기

```sh
x man -k disk
```

예제: fzf를 사용하여 man 페이지를 나열하고 선택하기

```sh
x man --fzf
```

예제: mankier를 사용하여 tar 명령어 옵션 설명하기

```sh
x man --explain "tar -czvf"
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x man -k](/ko/mod/man/-k.md) | man 페이지에서 키워드 찾기 |
| [x man --explain](/ko/mod/man/--explain.md) | mankier를 사용하여 명령어 설명하기 |
| [x man --fzf](/ko/mod/man/--fzf.md) | fzf를 사용하여 현재 시스템의 모든 man 페이지 나열하기 |
