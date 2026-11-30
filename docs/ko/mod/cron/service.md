---
url: /ko/mod/cron/service.md
---
# x cron service

cron 데몬 관리


::: tip
데몬이 예기치 않게 중지되었나요? x cron service status 로 확인하고 service log 로 로그를 살펴보세요
:::


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x cron service start](#x-cron-service-start) | cron 데몬 시작 |
| [x cron service stop](#x-cron-service-stop) | cron 데몬 중지 |
| [x cron service restart](#x-cron-service-restart) | cron 데몬 재시작 |
| [x cron service status](#x-cron-service-status) | cron 데몬 상태 표시 |
| [x cron service log](#x-cron-service-log) | cron 데몬 로그 표시 |
| [x cron service run](#x-cron-service-run) | cron 데몬을 포그라운드로 실행 (출력을 로그로 리디렉션) |


### x cron service start

cron 데몬 시작


- **사용법**:

```sh
x cron service start
```

### x cron service stop

cron 데몬 중지


- **사용법**:

```sh
x cron service stop
```

### x cron service restart

cron 데몬 재시작


- **사용법**:

```sh
x cron service restart
```

### x cron service status

cron 데몬 상태 표시


- **사용법**:

```sh
x cron service status
```

### x cron service log

cron 데몬 로그 표시


- **사용법**:

```sh
x cron service log [OPTIONS] [FLAGS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `-n` |  | 마지막 N 줄의 로그 출력 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-f` | 로그 출력을 계속 추적 |


### x cron service run

cron 데몬을 포그라운드로 실행 (출력을 로그로 리디렉션)


- **사용법**:

```sh
x cron service run
```