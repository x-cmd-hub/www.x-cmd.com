---
url: /ko/mod/tailer/pub.md
---
# x tailer pub

모든 구독자에게 메시지를 게시합니다

## 예시

예: 모든 구독자에게 메시지를 게시합니다

```sh
x tailer pub /tmp/subscriptions "hello world"
```

예: 일회성 구독자에게만 게시합니다

```sh
x tailer pub --once /tmp/subscriptions "hello world"
```

## 사용법

```sh
x tailer pub [FLAGS] <#1> <#2>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 구독 디렉터리 경로 |
| `#2` | 게시할 메시지(개행을 포함할 수 없음) |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--once` | 일회성 구독자에게만 게시합니다 |
