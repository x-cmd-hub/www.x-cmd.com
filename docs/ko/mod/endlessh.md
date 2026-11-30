---
url: /ko/mod/endlessh.md
---
# x endlessh

endlessh 모듈은 endlessh-go에 빠른 시작 및 관리 기능을 제공하는 Docker 기반 래퍼 모듈입니다.

endlessh-go(https://github.com/shizunge/endlessh-go)는 Go로 구현된 허니팟 도구입니다. 응답을 지연시켜 악성 스캐너나 자동화된 공격 스크립트를 중단 상태로 만들어 공격자의 시간과 자원을 소모시키는 등 endlessh의 강력한 기능을 물려받습니다.

endlessh와 달리 Prometheus 메트릭과 Grafana 대시보드를 내보내어 공격 출처를 더 직관적으로 시각화할 수 있습니다(시각화 대시보드가 필요한 사용자는 endlessh-go의 Github 저장소에서 자세한 단계를 확인할 수 있습니다).

## 예시

기본 설정으로 endlessh 컨테이너를 생성하고 실행

```sh
x endlessh run
```

'test'라는 이름의 endlessh 컨테이너를 생성하고 시작

```sh
x endlessh run --name test
```

ssh로 포트 2222에서 실행 중인 endlessh 컨테이너에 접속

```sh
x endlessh test
```

실행 중인 endlessh 컨테이너의 로그를 표시

```sh
x endlessh log
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x endlessh run](/ko/mod/endlessh/run.md) | endlessh 컨테이너를 생성하고 실행 |
| [x endlessh test](/ko/mod/endlessh/test.md) | ssh로 실행 중인 endlessh 컨테이너에 접속 |
| [x endlessh log](/ko/mod/endlessh/log.md) | 실행 중인 endlessh 컨테이너의 로그를 표시 |
| [x endlessh status](/ko/mod/endlessh/status.md) | endlessh 컨테이너의 상태 정보를 표시 |
| [x endlessh stop](/ko/mod/endlessh/stop.md) | endlessh 컨테이너 중지 |
| [x endlessh restart](/ko/mod/endlessh/restart.md) | endlessh 컨테이너 재시작 |
