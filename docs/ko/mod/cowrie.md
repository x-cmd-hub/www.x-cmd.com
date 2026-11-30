---
url: /ko/mod/cowrie.md
---
# x cowrie

Docker를 기반으로 한 cowrie 모듈은 cowrie를 간단히 실행하고 관리할 수 있는 방법을 제공하여, 사용자가 자체 허니팟 환경을 설정하고 테스트하기 쉽게 만듭니다.

Cowrie (https://github.com/cowrie/cowrie)는 오픈소스 대화형 허니팟 프로젝트입니다. 실제 SSH 및 Telnet 서비스 환경을 시뮬레이션하여 공격자가 허니팟 안에서 자유롭게活動할 수 있게 하고, 그 모든 행동을 기록하여 나중에 공격 패턴 분석과 악성코드 수집에 활용합니다.

## 예시

기본 설정을 사용하여 cowrie 컨테이너를 생성하고 실행하기

```sh
x cowrie run
```

'test'라는 이름의 Cowrie 컨테이너를 생성하고 시작하기

```sh
x cowrie run --name test
```

ssh를 사용하여 2223 포트에서 실행 중인 cowrie 컨테이너에 연결하기

```sh
x cowrie test
```

cowrie 컨테이너의 실행 로그 표시하기

```sh
x cowrie log
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x cowrie run](/ko/mod/cowrie/run.md) | cowrie 컨테이너를 생성하고 실행하기 |
| [x cowrie test](/ko/mod/cowrie/test.md) | ssh를 사용하여 실행 중인 Cowrie 컨테이너에 연결하기 |
| [x cowrie log](/ko/mod/cowrie/log.md) | cowrie 컨테이너의 로그 표시하기 |
| [x cowrie status](/ko/mod/cowrie/status.md) | cowrie 컨테이너의 상태 표시하기 |
| [x cowrie stop](/ko/mod/cowrie/stop.md) | cowrie 컨테이너 중지하기 |
| [x cowrie restart](/ko/mod/cowrie/restart.md) | cowrie 컨테이너 다시 시작하기 |
