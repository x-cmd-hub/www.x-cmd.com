---
url: /ko/mod/worker/stop.md
---
# x worker stop

지정된 워커 프로세스를 중지하고 상태 파일을 제거


::: tip
프로세스가 멈추지 않나요? --timeout을 늘리세요(기본 3초). 타임아웃 후 SIGKILL이 전송됩니다. 로그와 cmd 파일은 보존됩니다
:::


## 사용법

```sh
x worker stop [OPTIONS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--ns` |  | 네임스페이스 지정 |
| `--name` |  | 워커 이름 지정 |
| `--timeout` |  | SIGKILL을 강제하기 전에 SIGTERM을 기다리는 초 |
