---
url: /ko/mod/tailer/unsub.md
---
# x tailer unsub

메시지 큐 구독 해지

## 예시

예: mymq 구독 해지

```sh
x tailer unsub /tmp/subscriptions mymq
```

예: mymq 일회성 구독 해지

```sh
x tailer unsub --once /tmp/subscriptions mymq
```

## 사용법

```sh
x tailer unsub [FLAGS] <#1> <#2>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 구독 디렉터리 경로 |
| `#2` | 구독자 이름 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--once` | 일회성 구독 해지 |
