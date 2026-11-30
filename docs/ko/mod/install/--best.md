---
url: /ko/mod/install/--best.md
---
# x install --best

우선순위에 따라 최선의 설치 방법을 자동 선택

## 예시

bun 설치에 최선의 방법을 자동 선택

```sh
x install --best bun
```

bun의 최적 설치 명령 출력(실행하지 않음)

```sh
x install --best --printcmd bun
```

brew를 우선으로 bun을 설치하고, 대체로 xpkg 사용

```sh
x install --best --priority brew,xpkg bun
```

최선의 방법으로 일괄 설치

```sh
x install --best bun vim
```

## 사용법

```sh
x install --best [OPTIONS] [FLAGS] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 설치할 소프트웨어 이름 |


## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `-p`, `--priority` |  | 쉼표로 구분된 도구 우선순위 목록(예: brew,apt,uv) |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--printcmd`, `--dry-run` | 최적의 설치 명령 출력(실행하지 않음) |
