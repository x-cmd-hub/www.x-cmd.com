---
url: /ko/mod/slash/ls.md
---
# x slash ls

등록된 모든 slash command를 나열하기

## 예시

모든 slash command 나열하기

```sh
x slash ls
```

TSV 형식으로 출력하기

```sh
x slash ls --tsv
```

명령 이름만 출력하기

```sh
x slash ls --word
```

## 사용법

```sh
x slash ls [FLAGS]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--tsv` | TSV 형식으로 출력하기 |
| `--app` | 대화형 앱 인터페이스 사용하기 |
| `--word` | 명령 이름만 출력하기 |
| `--advise` | 명령 완성을 위해 name:desc 형식으로 출력하기 |
