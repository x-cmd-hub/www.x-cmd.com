---
url: /ko/mod/tailer/sublist.md
---
# x tailer sublist

모든 구독자 나열

## 예시

예: 모든 구독자 나열

```sh
x tailer sublist /tmp/subscriptions
```

예: 일회성 구독자만 표시

```sh
x tailer sublist --once /tmp/subscriptions
```

예: 상시 구독자만 표시

```sh
x tailer sublist --always /tmp/subscriptions
```

## 사용법

```sh
x tailer sublist [FLAGS] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 구독 디렉터리 경로 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--once` | 일회성 구독자만 표시 |
| `--always` | 상시 구독자만 표시 |
