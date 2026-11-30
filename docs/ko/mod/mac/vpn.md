---
url: /ko/mod/mac/vpn.md
---
# x mac vpn

VPN 연결 관리

## 예시

사용 가능한 모든 VPN 연결 목록 표시

```sh
x mac vpn ls
```

MyVPN이라는 이름의 VPN 연결 시작

```sh
x mac vpn start MyVPN
```

MyVPN이라는 이름의 VPN 연결 중지

```sh
x mac vpn stop MyVPN
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mac vpn ls](#x-mac-vpn-ls) | 사용 가능한 VPN 연결 목록 표시 |
| [x mac vpn status](#x-mac-vpn-status) | 지정한 VPN 연결의 상태 확인 |
| [x mac vpn show](#x-mac-vpn-show) | 지정한 VPN 연결의 구성 표시 |
| [x mac vpn start](#x-mac-vpn-start) | 지정한 VPN 연결 시작 |
| [x mac vpn stop](#x-mac-vpn-stop) | 지정한 VPN 연결 중지 |


### x mac vpn ls

사용 가능한 VPN 연결 목록 표시


- **사용법**:

```sh
x mac vpn ls
```

### x mac vpn status

지정한 VPN 연결의 상태 확인


- **사용법**:

```sh
x mac vpn status <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | VPN 이름 |


### x mac vpn show

지정한 VPN 연결의 구성 표시


- **사용법**:

```sh
x mac vpn show <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | VPN 이름 |


### x mac vpn start

지정한 VPN 연결 시작


- **사용법**:

```sh
x mac vpn start <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | VPN 이름 |


### x mac vpn stop

지정한 VPN 연결 중지


- **사용법**:

```sh
x mac vpn stop <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | VPN 이름 |
