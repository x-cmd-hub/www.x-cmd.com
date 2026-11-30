---
url: /ko/mod/claw/service.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> service

x claw 백그라운드 서비스 관리


::: tip 서비스 작업은 x claw start/stop/restart/status/log 로 직접 호출할 수도 있습니다.
install/uninstall 를 사용하여 시작 시 서비스 항목을 등록하거나 제거하십시오.
:::


## 예시

예: claw 백그라운드 서비스 시작

```sh
x claw service start
```

예: claw 를 시작 서비스로 등록

```sh
x claw service install
```

예: 시작 서비스에서 claw 제거

```sh
x claw service uninstall
```

예: claw 서비스 상태 확인

```sh
x claw service status
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x claw service start](#x-claw-service-start) | x claw 백그라운드 서비스 시작 |
| [x claw service stop](#x-claw-service-stop) | x claw 백그라운드 서비스 중지 |
| [x claw service restart](#x-claw-service-restart) | x claw 백그라운드 서비스 재시작 |
| [x claw service status](#x-claw-service-status) | x claw 서비스 상태 표시 |
| [x claw service log](#x-claw-service-log) | x claw 서비스 로그 표시 |
| [x claw service install](#x-claw-service-install) | x claw 를 시작 서비스로 등록 |
| [x claw service uninstall](#x-claw-service-uninstall) | 시작 서비스에서 x claw 제거 |


### x claw service start

x claw 백그라운드 서비스 시작



::: tip x-claw-service 데몬만 시작하며 IM 플랫폼은 자동으로 연결되지 않습니다.
시작 후 `x claw connect <im>` 로 플랫폼을 연결할 수 있습니다. 예:



          x claw connect weixin



          x claw connect telegram



          x claw connect qywx



          x claw connect feishu:groups



          x claw connect feishu:oc_xxx



    활성 IM 채팅이 있으면 서비스 하트비트가 연결을 유지합니다.



    없으면 연결 가능한 추천 플랫폼이 로그에 남습니다.
:::


- **예시**:

시나리오: claw 백그라운드 서비스 시작

```sh
x claw start
```

시나리오: 서비스 시작 후 WeChat을 수동으로 연결합니다

```sh
x claw connect weixin
```

시나리오: 서비스 시작 후 모든 Feishu 그룹을 수동으로 연결합니다

```sh
x claw connect feishu:groups
```

- **사용법**:

```sh
x claw service start
```

### x claw service stop

x claw 백그라운드 서비스 중지



::: tip
X-Claw 백그라운드 서비스와 하트비트 워커를 중지합니다. IM 플랫폼 연결을 끊으려면 `x claw disconnect`를 사용하세요.
:::


- **예시**:

시나리오: claw 백그라운드 서비스와 하트비트 워커를 완전히 중지

```sh
x claw stop
```

- **사용법**:

```sh
x claw service stop
```

### x claw service restart

x claw 백그라운드 서비스 재시작



::: tip x-claw-service 데몬을 재시작하고 활성 IM 연결을 모두 복원합니다.
활성 IM 대화가 없으면 자동으로 연결되는 플랫폼이 없습니다.

연결을 관리하려면 `x claw connect <im>` / `x claw disconnect <im>`을 사용하세요.
:::


- **예시**:

시나리오: 서비스를 재시작하고 활성 IM 연결을 복원

```sh
x claw restart
```

시나리오: 구성을 변경한 후 게이트웨이를 재시작

```sh
x claw restart
```

- **사용법**:

```sh
x claw service restart
```

### x claw service status

x claw 서비스 상태 표시



::: tip 기본적으로 Overview / Heartbeat / IM Connections / Cron Jobs 를 포함한 사람이 읽기 쉬운 블록 형식으로 출력합니다.
기계 판독이 필요한 경우 `x claw status --yaml` 을 사용하세요.
:::


- **예시**:

시나리오: 게이트웨이가 실행 중인지 빠르게 확인하고 IM 연결 및 에이전트 상태를 확인합니다

```sh
x claw status
```

시나리오: 스크립트에서 파싱할 수 있도록 YAML을 출력합니다

```sh
x claw status --yaml
```

- **사용법**:

```sh
x claw service status [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--yaml` | 기계 판독 가능한 YAML 출력(기존 x claw status 동작과 동일) |


### x claw service log

x claw 서비스 로그 표시



::: tip 로그에는 모든 IM 플랫폼의 메시지 처리 및 하트비트 기록이 포함됩니다.
기본적으로 마지막 50개의 로그 항목을 표시한 뒤 실시간 출력을 이어서 봅니다.

여러 줄 항목(예: Agent 출력)을 지원합니다.

`D|claw:` 디버그 로그는 기본적으로 숨겨져 있으며 --debug로 표시할 수 있습니다.

하트비트 로그에는 식별하기 쉽도록 [HB] 접두사가 붙습니다.
:::


- **예시**:

시나리오: 마지막 50개의 로그 항목을 실시간으로 확인하여 최근 메시지 처리 또는 하트비트 문제 진단

```sh
x claw log
```

시나리오: 최근 30분간의 로그 확인

```sh
x claw log --since 30m
```

시나리오: 마지막 100개의 로그 항목 확인

```sh
x claw log --last 100
```

시나리오: 전체 이력 로그 확인

```sh
x claw log --all
```

시나리오: claw 디버그 정보를 포함한 전체 로그 확인

```sh
x claw log --debug
```

- **사용법**:

```sh
x claw service log [OPTIONS] [FLAGS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--since` |  | 지정된 시간 이후의 로그를 표시합니다 |
| `--last` |  | 최상위 로그 항목 마지막 N개만 표시합니다 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--all` | 전체 이력을 출력합니다(기본적으로 마지막 50개 항목 표시) |
| `--debug` | claw 모듈의 디버그 로그를 표시합니다(기본적으로 숨겨짐) |


### x claw service install

x claw 를 시작 서비스로 등록



::: tip 서비스가 실행 중이 아니면 등록하기 전에 시작됩니다.
등록 후에는 시스템 부팅 시 claw 가 자동으로 시작됩니다.
:::


- **예시**:

예: claw 를 시작 서비스로 등록

```sh
x claw service install
```

예: 배포 후 자동 시작 활성화

```sh
x claw service install
```

- **사용법**:

```sh
x claw service install
```

### x claw service uninstall

시작 서비스에서 x claw 제거



::: tip
서비스는 부팅 시 자동으로 시작되지 않지만, 실행 중인 서비스는 중지되지 않습니다.
:::


- **예시**:

예: 시작 서비스에서 claw 제거

```sh
x claw service uninstall
```

예: 제거하기 전에 시작 항목 정리

```sh
x claw service uninstall
```

- **사용법**:

```sh
x claw service uninstall
```