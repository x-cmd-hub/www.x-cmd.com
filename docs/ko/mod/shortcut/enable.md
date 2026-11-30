---
url: /ko/mod/shortcut/enable.md
---
# x shortcut enable

바로가기 활성화

## 예시

mac 이라는 바로가기를 활성화

```sh
x shortcut enable mac
```

darwin 시스템의 m 바로가기를 활성화

```sh
x shortcut enable --platform darwin m
```

x-cmd 필드가 mac인 모든 바로가기를 활성화

```sh
x shortcut enable --by x-cmd mac
```

openai 카테고리 내의 모든 바로가기를 활성화

```sh
x shortcut enable --by category openai
```

## 사용법

```sh
x shortcut enable [OPTIONS] [SUB_COMMAND]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--platform` |  | 특정 플랫폼의 바로가기만 활성화 |
| `--by` |  | 지정된 필드로 일괄 활성화 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x shortcut enable --set](#x-shortcut-enable-set) | 바로가기를 활성화하고 설정합니다(찾지 못하면 set 실행) |


### x shortcut enable --set

바로가기를 활성화하고 설정합니다(찾지 못하면 set 실행)


- **사용법**:

```sh
x shortcut enable --set
```