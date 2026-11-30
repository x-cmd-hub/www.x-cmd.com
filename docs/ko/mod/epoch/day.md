---
url: /ko/mod/epoch/day.md
---
# x epoch day

현재 정수 일 번호 (epoch/86400, 같은 날 안에서는 고정)

## 예시

예제: 현재 정수 일 번호

```sh
x epoch day
```

예제: 일 번호를 경로 세그먼트로 사용 (일 단위 아카이브에 적합)

```sh
mkdir -p "$HOME/data/$(x epoch day)"
```

## 사용법

```sh
x epoch day|day_
```