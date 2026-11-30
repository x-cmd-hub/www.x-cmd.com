---
url: /ko/mod/eget/unuse.md
---
# x eget unuse

use로 설치한 바이너리를 제거한다

## 예시

rg 제거

```sh
x eget unuse rg
```

owner/repo 로 제거

```sh
x eget unuse BurntSushi/ripgrep
```

전부 제거

```sh
x eget unuse --all
```

## 사용법

```sh
x eget unuse [FLAGS]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--all` | use 로 설치된 모든 바이너리 제거 |
