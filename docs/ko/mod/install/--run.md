---
url: /ko/mod/install/--run.md
---
# x install --run

설치 명령을 실행하여 소프트웨어를 설치합니다(기본적으로 대화형 선택)

## 예시

대화형으로 Git 설치 명령을 선택하고 실행

```sh
x install git
```

brew로 jq를 자동으로 설치

```sh
x install --auto brew/jq
```

bun 설치에 최선의 방법을 자동 선택

```sh
x install --auto best/bun
```

## 사용법

```sh
x install --run [FLAGS] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 소프트웨어 이름 또는 brew/jq, sys/git, best/bun 같은 접두사 형식 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--auto` | 접두사에 따라 자동으로 라우팅(brew/*, apt/*, npm/*, sys/*, best/* 등) |
