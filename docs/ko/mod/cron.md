---
url: /ko/mod/cron.md
---
# x cron

add, remove, list, 매칭 테스트를 지원하는 가벼운 cron 작업 스케줄러.

작업은 네임스페이스별로 격리되며 네임스페이스별 시간대 설정을 지원합니다.

표준 cron 시간 형식(분 시 일 월 요)을 지원합니다.

각 작업은 cron 패턴, cmd 스크립트 및 선택적 설명을 포함하는 디렉터리로 저장됩니다.


::: tip 세 가지의 구분: cron = 반복 예약 작업(cron mission, 여러 작업 포함); bgjob = 일회성 백그라운드 작업; worker = 상주 백그라운드 프로세스(예: 데몬).
전체 비교는 x bgjob --help 참조.
:::


## 예시

예: 5분마다 실행되는 설명 있는 작업 추가

```sh
x cron add --name myjob --desc "say hello" "*/5 * * * *" "echo hello"
```

예: 한 번만 실행되는 작업 추가

```sh
x cron add --once --name greeting "0 9 * * *" "echo good morning"
```

예: 모든 작업 나열하기

```sh
x cron ls
```

예: 작업 삭제

```sh
x cron rm myjob
```

예: 현재 시각이 cron 패턴과 일치하는지 테스트

```sh
x cron match "*/5 * * * *"
```

예: 지정한 시각이 cron 패턴과 일치하는지 테스트

```sh
x cron match "*/5 * * * *" "30 8 16 4 4"
```

예: 현재 네임스페이스의 예약 시간대 설정

```sh
x cron tz Asia/Shanghai
```

예: cron 데몬 시작

```sh
x cron service start
```

예: 네임스페이스 데몬을 포그라운드에서 디버그

```sh
x cron run --ns mynamespace
```

예: 일회성 작업을 수동으로 실행

```sh
x cron runonce
```

예: 지정한 작업을 직접 실행하여 테스트

```sh
x cron exec myjob
```

예: 작업의 최근 실행 상세 보기

```sh
x cron history myjob
```

예: 지정한 타임스탬프의 실행 상세 보기

```sh
x cron history myjob 1715673705
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x cron add](/ko/mod/cron/add.md) | cron 작업 추가 |
| [x cron rm](/ko/mod/cron/rm.md) | 이름으로 작업 삭제 |
| [x cron ls](/ko/mod/cron/ls.md) | 현재 네임스페이스의 모든 작업 나열 (TSV: name pattern desc once last_start last_end last_status last_exit_code cmd) |
| [x cron match](/ko/mod/cron/match.md) | 지정한 시각이 cron 패턴과 일치하는지 테스트 (기본값은 현재 시각) |
| [x cron tz](/ko/mod/cron/tz.md) | 작업 예약 시간대 설정 |
| [x cron run](/ko/mod/cron/run.md) | cron 데몬을 포그라운드로 실행 (매 분마다 확인하여 일치하는 작업 실행) |
| [x cron runonce](/ko/mod/cron/runonce.md) | 현재 시각과 일치하는 모든 작업을 한 번 실행 (루프 없음) |
| [x cron history](/ko/mod/cron/history.md) | cron 작업의 실행 상세 보기 (타임스탬프를 생략하면 최근 실행을 표시) |
| [x cron exec](/ko/mod/cron/exec.md) | 지정한 작업의 명령을 직접 실행 (테스트를 위해 cron 시간 일치 무시) |
| [x cron service](/ko/mod/cron/service.md) | cron 데몬 관리 |
