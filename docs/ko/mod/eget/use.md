---
url: /ko/mod/eget/use.md
---
# x eget use

바이너리를 ~/.local/bin에 설치한다


::: tip
먼저 snap할 필요 없이 — 자동으로 다운로드하고 설치합니다. snap 캐시가 있으면 사용합니다.
:::


## 예시

이름만으로 설치한다 (자동으로 jqlang/jq로 해석됨)

```sh
x eget use jq
```

owner/repo로 설치한다

```sh
x eget use BurntSushi/ripgrep
```

특정 버전을 설치한다

```sh
x eget use --tag 0.55.0 junegunn/fzf
```

사용자 지정 디렉터리에 설치한다

```sh
x eget use --to /usr/local/bin cli/cli
```

기존 바이너리를 덮어쓴다

```sh
x eget use --force fzf
```

## 사용법

```sh
x eget use [OPTIONS] [FLAGS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--to` |  | 대상 디렉터리 (기본값 ~/.local/bin) |
| `-t`, `--tag` |  | 릴리스 버전 태그를 지정한다 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--force` | 기존 파일을 덮어쓴다 |
