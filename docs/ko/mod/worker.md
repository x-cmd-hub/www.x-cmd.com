---
url: /ko/mod/worker.md
---
# x worker

시작, 중지, 조회, 생존 확인, 목록 기능을 갖춘 백그라운드 워커 프로세스 관리자.

네임스페이스와 이름으로 워커를 분리하고, 프로세스 핑거프린트로 생존 여부를 확인합니다.


::: tip 3가지 비교: worker는 상주 백그라운드 프로세스(예: 데몬), bgjob는 일회성 백그라운드 작업, cron은 반복되는 예약 작업입니다.
전체 비교는 x bgjob --help를 참고하세요.
:::


## 예시

예시: mytask라는 이름의 백그라운드 워커 시작

```sh
x worker run --name mytask -- my_command arg1
```

예시: mytask라는 이름의 백그라운드 워커 중지

```sh
x worker stop --name mytask
```

예시: 워커가 살아 있는지 확인

```sh
x worker isalive --name mytask
```

예시: 워커 정보 표시 (PID, 시작 시간, 상태)

```sh
x worker info --name mytask
```

예시: 모든 워커 나열

```sh
x worker ls
```

예시: 사용자 정의 네임스페이스에서 워커 시작

```sh
x worker run --ns myapp --name worker1 -- my_script.sh
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x worker run](/ko/mod/worker/run.md) | 백그라운드 워커 프로세스 시작 |
| [x worker stop](/ko/mod/worker/stop.md) | 지정된 워커 프로세스를 중지하고 상태 파일을 제거 |
| [x worker isalive](/ko/mod/worker/isalive.md) | 지정된 워커 프로세스가 아직 실행 중인지 확인 |
| [x worker info](/ko/mod/worker/info.md) | 워커 상세 정보 표시 |
| [x worker ls](/ko/mod/worker/ls.md) | 모든 워커 나열 |
