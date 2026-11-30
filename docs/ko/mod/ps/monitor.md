---
url: /ko/mod/ps/monitor.md
---
# x ps monitor

단일 PID의 CPU/메모리 사용량을 1초마다 폴링하고 마지막에 cpu, rss_kb, threads 및 (Linux의 경우) children의 min/max/avg를 포함한 YAML 요약을 출력합니다. 기본 샘플 수는 5이며, -c 0을 사용하면 Ctrl-C 또는 프로세스 종료까지 계속 실행됩니다.

## 예시

예시: PID 1234 모니터링(기본 5개 샘플)

```sh
x ps monitor 1234
```

예시: 60개 샘플(약 1분)

```sh
x ps monitor --count 60 1234
```

예시: 계속 실행하고 Ctrl-C로 종료

```sh
x ps monitor --count 0 1234
```

## 사용법

```sh
x ps monitor <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 대상 프로세스 ID |
