---
url: /ko/mod/shortcut/set.md
---
# x shortcut set

바로가기 이름과 대상 명령 문자열을 설정

## 예시

`xd` 를 `x docker` 의 바로가기로 설정

```sh
x shortcut set --x-cmd docker xd
```

`m` 를 `x mac` 의 바로가기로 설정

```sh
x shortcut set --x-cmd mac m
```

`ll` 를 `ls -lah` 의 바로가기로 설정

```sh
x shortcut set --cmd 'ls -lah' ll
```

`dps` 를 `x docker ps` 의 바로가기로 설정

```sh
x shortcut set --x-cmd 'docker ps' dps
```

`gs` 를 `git status` 의 바로가기로 설정

```sh
x shortcut set --cmd 'git status' gs
```

`gl` 를 `git log --oneline -20` 의 바로가기로 설정

```sh
x shortcut set --cmd 'git log --oneline -20' gl
```

`xd` 의 advise 완성 파일을 설정

```sh
x shortcut set --advise x-advise://docker/advise.jso xd
```

openai 카테고리 아래에 chat 바로가기 설정

```sh
x shortcut set --category openai --x-cmd openai chat
```

## 사용법

```sh
x shortcut set [OPTIONS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--platform` |  | 바로가기를 특정 플랫폼에서만 사용하도록 제한 |
| `--cmd` |  | 바로가기가 실행할 명령을 지정합니다. `--x-cmd` 와 동시에 사용할 수 없습니다 |
| `--x-cmd` |  | 바로가기가 실행할 x-cmd 모듈 명령을 지정합니다. `--cmd` 와 동시에 사용할 수 없습니다 |
| `--category` |  | 바로가기 이름의 카테고리를 지정 |
| `--advise` |  | 바로가기 이름의 advise 완성 파일을 지정 |
| `--status` |  | 바로가기 이름의 상태를 지정 |
