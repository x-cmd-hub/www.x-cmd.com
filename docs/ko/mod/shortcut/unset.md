---
url: /ko/mod/shortcut/unset.md
---
# x shortcut unset

바로가기 삭제

## 예시

mac 이라는 바로가기를 삭제

```sh
x shortcut unset mac
```

darwin 시스템의 m 바로가기를 삭제

```sh
x shortcut unset --platform darwin m
```

x-cmd 필드가 mac인 모든 바로가기를 삭제

```sh
x shortcut unset --by x-cmd mac
```

`ls -lah` 를 가리키는 모든 바로가기를 삭제

```sh
x shortcut unset --by cmd 'ls -lah'
```

openai 카테고리 내의 모든 바로가기를 삭제

```sh
x shortcut unset --by category openai
```

## 사용법

```sh
x shortcut unset [OPTIONS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--platform` |  | 특정 플랫폼의 바로가기 설정만 삭제 |
| `--by` |  | 지정된 필드로 검색하여 삭제 |
