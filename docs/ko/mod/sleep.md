---
url: /ko/mod/sleep.md
---
# x sleep

지정한 시간만큼 실행을 일시 중지하거나 주기적인 작업을 예약합니다.

1s, 1m, 1h, 1d 같은 사람이 읽기 쉬운 시간 형식을 지원합니다.

타임스탬프를 주기적으로 출력하는 beacon과 명령을 예약 실행하는 schd도 제공합니다.


::: tip 시간 형식: s(초), m(분), h(시간), d(일)
예: 30s, 5m, 2h, 1d
:::


## 예시

예: 5초 동안 일시 중지

```sh
x sleep 5s
```

예: 30초 동안 일시 중지

```sh
x sleep 30s
```

예: 1분 동안 일시 중지

```sh
x sleep 1m
```

예: 1분 동안 일시 중지 후 명령 실행

```sh
x sleep 1m echo "Hello"
```

예: 5분 동안 일시 중지

```sh
x sleep 5m
```

예: 1시간 동안 일시 중지

```sh
x sleep 1h
```

예: 2시간 동안 일시 중지

```sh
x sleep 2h
```

예: 1일 동안 일시 중지

```sh
x sleep 1d
```

예: 복합 시간으로 일시 중지 (1시간 30분)

```sh
x sleep 1h 30m
```

예: 5초마다 타임스탬프 출력 (무한 루프)

```sh
x sleep beacon
```

예: 1초마다 타임스탬프 출력

```sh
x sleep beacon 1s
```

예: 10초마다 타임스탬프 출력

```sh
x sleep beacon 10s
```

예: 1분마다 타임스탬프 출력

```sh
x sleep beacon 1m
```

예: 5초마다 명령 실행 (무한)

```sh
x sleep schd -i 5s echo "tick"
```

예: 5초마다 명령을 총 10회 실행

```sh
x sleep schd -i 5s -n 10 echo "tick"
```

예: 1분마다 ls 실행 (무한)

```sh
x sleep schd -i 1m -- ls -la
```

예: 10초마다 테스트를 총 5회 실행

```sh
x sleep schd -i 10s -n 5 -- make test
```

예: 1시간마다 백업 스크립트 실행

```sh
x sleep schd -i 1h -- backup.sh
```

예: 일시 중지 후 다른 명령을 이어서 실행

```sh
x sleep 5s && echo "Done"
```

예: 카운터와 함께 루프에서 사용

```sh
for i in 1 2 3; do x sleep 1s; echo $i; done
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x sleep beacon](/ko/mod/sleep/beacon.md) | 타임스탬프를 주기적으로 출력합니다 (무한 루프, Ctrl-C 로 중지) |
| [x sleep schd](/ko/mod/sleep/schd.md) | 지정된 간격으로 명령 실행을 예약합니다 |
