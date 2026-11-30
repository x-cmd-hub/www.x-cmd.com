---
url: /ko/mod/timeout.md
---
# x timeout

`timeout` 명령을 감싸는 이식성 래퍼로, busybox/cosmo로의 자동 폴백을 처리합니다.

신호 선택, 타임아웃 후 강제 종료, 상세 모드, 포그라운드 실행, 종료 상태 보존을 지원합니다.


::: tip
외부 명령이 아닌 셸 함수에 시간 제한을 적용하려면 `tmo` 모듈을 사용하세요
:::

::: tip
시간 형식: 1s, 1m, 1h, 1d (초, 분, 시, 일)
:::

::: tip
명령이 시간이 초과되기 전에 완료되면 명령 자체의 종료 상태로 종료됩니다
:::


## 예시

예: 10초 타임아웃으로 명령 실행

```sh
x timeout 10s command arg1 arg2
```

예: 30초 타임아웃으로 스크립트 실행 및 TERM 시그널 전송

```sh
x timeout -s TERM 30s ./script.sh
```

예: 30초 타임아웃으로 스크립트 실행 후 5초 뒤 강제 종료

```sh
x timeout -k 5s 30s ./script.sh
```

예: 타임아웃으로 명령 실행 후 상세 출력 표시

```sh
x timeout --verbose 10s ping example.com
```

예: 타임아웃으로 명령 실행 후 종료 상태 보존

```sh
x timeout --preserve-status 60s some_command
```

## 사용법

```sh
x timeout [OPTIONS] [FLAGS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `-s`, `--signal` |  | 시간 초과 시 전송할 시그널을 지정 |
| `-k`, `--kill-after` |  | 타임 초과 후 일정 시간이 지나면 프로세스를 강제 종료 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--verbose`, `-v` | 상세 출력 표시 |
| `--preserve-status` | 시간 초과가 발생해도 명령의 종료 상태를 보존 |
