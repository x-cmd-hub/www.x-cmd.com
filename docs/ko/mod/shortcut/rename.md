---
url: /ko/mod/shortcut/rename.md
---
# x shortcut rename

바로가기 이름 바꾸기

## 예시

바로가기 m 의 이름을 mcli 로 변경

```sh
x shortcut rename m mcli
```

darwin 시스템에서 바로가기 m 의 이름을 mcli 로 변경

```sh
x shortcut rename --platform darwin m mcli
```

## 사용법

```sh
x shortcut rename [OPTIONS] <#1> <#2>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 원래 바로가기 이름 |
| `#2` | 새 바로가기 이름 |


## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--platform` |  | 특정 플랫폼의 바로가기만 이름 변경 |
