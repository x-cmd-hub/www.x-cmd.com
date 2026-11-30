---
url: /ko/mod/mac/proxy.md
---
# x mac proxy

Wi-Fi 네트워크 프록시 설정 관리. 'x mac wifi proxy' 단축키.

## 예시

현재 Wi-Fi 네트워크 프록시 상태 보기

```sh
m proxy
```

Wi-Fi 네트워크 프록시 활성화 후 프록시를 127.0.0.1:8080으로 설정

```sh
m proxy enable 127.0.0.1:8080
```

Wi-Fi 네트워크 프록시 활성화 후 프록시를 127.0.0.1:8080으로 설정

```sh
m proxy enable 8080
```

Wi-Fi 네트워크 프록시 비활성화

```sh
m proxy disable
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mac proxy status](#x-mac-proxy-status) | 현재 Wi-Fi 네트워크 프록시 상태 보기 |
| [x mac proxy enable](#x-mac-proxy-enable) | Wi-Fi 네트워크 프록시 활성화 후 프록시 서버 및 포트 설정 |
| [x mac proxy disable](#x-mac-proxy-disable) | Wi-Fi 네트워크 프록시 비활성화 |


### x mac proxy status

현재 Wi-Fi 네트워크 프록시 상태 보기


- **사용법**:

```sh
x mac proxy status
```

### x mac proxy enable

Wi-Fi 네트워크 프록시 활성화 후 프록시 서버 및 포트 설정


- **사용법**:

```sh
x mac proxy enable <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 프록시 서버와 포트는 &lt;server ip&gt;:&lt;port&gt; 형식 또는 &lt;port&gt; 만 입력해야 합니다 |


### x mac proxy disable

Wi-Fi 네트워크 프록시 비활성화


- **사용법**:

```sh
x mac proxy disable
```