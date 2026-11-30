---
url: /ko/mod/mac/ntp.md
---
# x mac ntp

네트워크 시간 프로토콜(NTP) 설정 관리

## 예시

현재 NTP 상태 표시

```sh
x mac ntp status
```

네트워크 시간 동기화를 활성화하여 시스템이 자동으로 시간을 동기화하도록 합니다

```sh
x mac ntp enable
```

NTP 서버를 time.asia.apple.com으로 설정

```sh
x mac ntp set time.asia.apple.com
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mac ntp status](#x-mac-ntp-status) | 현재 NTP 상태(활성화 여부와 설정된 시간 서버) 표시 |
| [x mac ntp enable](#x-mac-ntp-enable) | 네트워크 시간 동기화를 활성화하여 시스템이 자동으로 시간을 동기화하도록 합니다 |
| [x mac ntp disable](#x-mac-ntp-disable) | 네트워크 시간 동기화를 비활성화하고 자동 시간 업데이트를 중지 |
| [x mac ntp set](#x-mac-ntp-set) | NTP 서버 주소 설정 |


### x mac ntp status

현재 NTP 상태(활성화 여부와 설정된 시간 서버) 표시


- **사용법**:

```sh
x mac ntp status
```

### x mac ntp enable

네트워크 시간 동기화를 활성화하여 시스템이 자동으로 시간을 동기화하도록 합니다


- **사용법**:

```sh
x mac ntp enable
```

### x mac ntp disable

네트워크 시간 동기화를 비활성화하고 자동 시간 업데이트를 중지


- **사용법**:

```sh
x mac ntp disable
```

### x mac ntp set

NTP 서버 주소 설정


- **사용법**:

```sh
x mac ntp set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | NTP 서버 주소 |
