---
url: /ko/mod/shortcut/disable.md
---
# x shortcut disable

바로가기 비활성화

## 예시

mac 이라는 바로가기를 비활성화

```sh
x shortcut disable mac
```

darwin 시스템의 m 바로가기를 비활성화

```sh
x shortcut disable --platform darwin m
```

word 필드가 m인 모든 바로가기를 비활성화

```sh
x shortcut disable --by word m
```

x-cmd 필드가 mac인 모든 바로가기를 비활성화

```sh
x shortcut disable --by x-cmd mac
```

`ls -lah` 를 가리키는 모든 바로가기를 비활성화

```sh
x shortcut disable --by cmd 'ls -lah'
```

openai 카테고리 내의 모든 바로가기를 비활성화

```sh
x shortcut disable --by category openai
```

## 사용법

```sh
x shortcut disable [OPTIONS] [SUB_COMMAND]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--platform` |  | 특정 플랫폼의 바로가기만 비활성화 |
| `--by` |  | 지정된 필드로 일괄 비활성화 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x shortcut disable --set](#x-shortcut-disable-set) | 바로가기를 비활성화하고 설정합니다(찾지 못하면 set 실행) |


### x shortcut disable --set

바로가기를 비활성화하고 설정합니다(찾지 못하면 set 실행)


- **사용법**:

```sh
x shortcut disable --set
```