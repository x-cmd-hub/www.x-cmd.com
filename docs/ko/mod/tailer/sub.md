---
url: /ko/mod/tailer/sub.md
---
# x tailer sub

메시지 큐 구독하기

## 예시

예: mymq 큐 구독

```sh
x tailer sub /tmp/subscriptions mymq /tmp/mq
```

예: mymq 큐를 일회성 구독

```sh
x tailer sub --once /tmp/subscriptions mymq /tmp/mq
```

## 사용법

```sh
x tailer sub [FLAGS] <#1> <#2> <#3>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 구독 디렉터리 경로 |
| `#2` | 구독자 이름 |
| `#3` | 메시지 큐 폴더 경로 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--once` | 일회성 구독, 게시 후 자동 해지됩니다 |
