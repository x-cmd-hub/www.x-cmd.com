---
url: /ko/mod/mac/fw.md
---
# x mac fw

방화벽 관리

## 예시

방화벽 정보 표시

```sh
x mac fw info
```

방화벽 활성화

```sh
x mac fw enable
```

Raycast 애플리케이션을 방화벽 규칙에 추가

```sh
x mac fw app add /Applications/Raycast.app
```

Stealth Mode를 활성화하여 호스트가 ping 및 특정 스캔에 응답하지 않도록 합니다

```sh
x mac fw stealth enable
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mac fw info](#x-mac-fw-info) | 방화벽 정보 표시 |
| [x mac fw enable](#x-mac-fw-enable) | 방화벽 활성화 |
| [x mac fw disable](#x-mac-fw-disable) | 방화벽 비활성화 |
| [x mac fw blockall](#x-mac-fw-blockall) | 방화벽의 "Block All Connections" 모드 제어 |
| [x mac fw app](#x-mac-fw-app) | 방화벽 규칙의 애플리케이션 관리 |
| [x mac fw logging](#x-mac-fw-logging) | 방화벽 로깅 관리 |
| [x mac fw stealth](#x-mac-fw-stealth) | 방화벽의 Stealth Mode 관리 |


### x mac fw info

방화벽 정보 표시


- **사용법**:

```sh
x mac fw info
```

### x mac fw enable

방화벽 활성화


- **사용법**:

```sh
x mac fw enable
```

### x mac fw disable

방화벽 비활성화


- **사용법**:

```sh
x mac fw disable
```

### x mac fw blockall

방화벽의 "Block All Connections" 모드 제어


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x mac fw blockall enable](#x-mac-fw-blockall-enable) | "Block All Incoming Connections" 모드를 활성화하여 모든 수신 연결을 거부 |
| [x mac fw blockall disable](#x-mac-fw-blockall-disable) | "Block All Incoming Connections" 모드를 비활성화하여 허용된 연결을 허용 |
| [x mac fw blockall status](#x-mac-fw-blockall-status) | "Block All Incoming Connections" 모드의 현재 상태 확인 |


### x mac fw blockall enable

"Block All Incoming Connections" 모드를 활성화하여 모든 수신 연결을 거부


- **사용법**:

```sh
x mac fw blockall enable
```

### x mac fw blockall disable

"Block All Incoming Connections" 모드를 비활성화하여 허용된 연결을 허용


- **사용법**:

```sh
x mac fw blockall disable
```

### x mac fw blockall status

"Block All Incoming Connections" 모드의 현재 상태 확인


- **사용법**:

```sh
x mac fw blockall status
```

### x mac fw app

방화벽 규칙의 애플리케이션 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x mac fw app ls](#x-mac-fw-app-ls) | 방화벽이 관리하는 애플리케이션 목록 표시 |
| [x mac fw app add](#x-mac-fw-app-add) | 애플리케이션을 방화벽 규칙에 추가 |
| [x mac fw app rm](#x-mac-fw-app-rm) | 지정된 애플리케이션을 방화벽 규칙에서 제거 |


### x mac fw app ls

방화벽이 관리하는 애플리케이션 목록 표시


- **사용법**:

```sh
x mac fw app ls
```

### x mac fw app add

애플리케이션을 방화벽 규칙에 추가


- **사용법**:

```sh
x mac fw app add <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 애플리케이션 경로 |


### x mac fw app rm

지정된 애플리케이션을 방화벽 규칙에서 제거


- **사용법**:

```sh
x mac fw app rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 애플리케이션 경로 |


### x mac fw logging

방화벽 로깅 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x mac fw logging status](#x-mac-fw-logging-status) | 현재 로깅 상태 및 옵션 표시 |
| [x mac fw logging enable](#x-mac-fw-logging-enable) | 로깅 활성화 |
| [x mac fw logging disable](#x-mac-fw-logging-disable) | 로깅 비활성화 |
| [x mac fw logging opt](#x-mac-fw-logging-opt) | 로그 레코드 수정 옵션 |


### x mac fw logging status

현재 로깅 상태 및 옵션 표시


- **사용법**:

```sh
x mac fw logging status
```

### x mac fw logging enable

로깅 활성화


- **사용법**:

```sh
x mac fw logging enable
```

### x mac fw logging disable

로깅 비활성화


- **사용법**:

```sh
x mac fw logging disable
```

### x mac fw logging opt

로그 레코드 수정 옵션


- **사용법**:

```sh
x mac fw logging opt <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 방화벽 로깅 옵션<br>`throttled` &#124; `brief` &#124; `detail` |


### x mac fw stealth

방화벽의 Stealth Mode 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x mac fw stealth status](#x-mac-fw-stealth-status) | Stealth Mode의 현재 상태 확인 |
| [x mac fw stealth enable](#x-mac-fw-stealth-enable) | Stealth Mode를 활성화하여 호스트가 ping 및 특정 스캔에 응답하지 않도록 합니다 |
| [x mac fw stealth disable](#x-mac-fw-stealth-disable) | Stealth Mode 비활성화 |


### x mac fw stealth status

Stealth Mode의 현재 상태 확인


- **사용법**:

```sh
x mac fw stealth status
```

### x mac fw stealth enable

Stealth Mode를 활성화하여 호스트가 ping 및 특정 스캔에 응답하지 않도록 합니다


- **사용법**:

```sh
x mac fw stealth enable
```

### x mac fw stealth disable

Stealth Mode 비활성화


- **사용법**:

```sh
x mac fw stealth disable
```