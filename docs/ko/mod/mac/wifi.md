---
url: /ko/mod/mac/wifi.md
---
# x mac wifi

Wi-Fi 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mac wifi scan](#x-mac-wifi-scan) | 모든 wifi 인터페이스와 주변의 사용 가능한 wifi 네트워크 검색 |
| [x mac wifi status](#x-mac-wifi-status) | Wi-Fi 상태 확인 |
| [x mac wifi enable](#x-mac-wifi-enable) | Wi-Fi 활성화 |
| [x mac wifi disable](#x-mac-wifi-disable) | Wi-Fi 비활성화 |
| [x mac wifi connect](#x-mac-wifi-connect) | 지정한 wifi 네트워크에 연결 |
| [x mac wifi prefer](#x-mac-wifi-prefer) | 관리되는 선호/기억된 wifi |
| [x mac wifi proxy](#x-mac-wifi-proxy) | Wi-Fi 네트워크 프록시 설정 관리 |


### x mac wifi scan

모든 wifi 인터페이스와 주변의 사용 가능한 wifi 네트워크 검색


- **사용법**:

```sh
x mac wifi scan
```

### x mac wifi status

Wi-Fi 상태 확인


- **사용법**:

```sh
x mac wifi status
```

### x mac wifi enable

Wi-Fi 활성화


- **사용법**:

```sh
x mac wifi enable
```

### x mac wifi disable

Wi-Fi 비활성화


- **사용법**:

```sh
x mac wifi disable
```

### x mac wifi connect

지정한 wifi 네트워크에 연결


- **사용법**:

```sh
x mac wifi connect <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | wifi 이름 |
| `#2` | wifi 비밀번호 |


### x mac wifi prefer

관리되는 선호/기억된 wifi


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x mac wifi prefer ls](#x-mac-wifi-prefer-ls) | 선호/기억된 wifi 목록 표시 |
| [x mac wifi prefer forget](#x-mac-wifi-prefer-forget) | 선호/기억된 wifi 네트워크 삭제 |


### x mac wifi prefer ls

선호/기억된 wifi 목록 표시


- **사용법**:

```sh
x mac wifi prefer ls
```

### x mac wifi prefer forget

선호/기억된 wifi 네트워크 삭제


- **사용법**:

```sh
x mac wifi prefer forget <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | wifi 이름 |


### x mac wifi proxy

Wi-Fi 네트워크 프록시 설정 관리


- **예시**:

현재 Wi-Fi 네트워크 프록시 상태 보기

```sh
x mac wifi proxy
```

Wi-Fi 네트워크 프록시 활성화 후 프록시를 127.0.0.1:8080으로 설정

```sh
x mac wifi proxy enable 127.0.0.1:8080
```

Wi-Fi 네트워크 프록시 활성화 후 프록시를 127.0.0.1:8080으로 설정

```sh
x mac wifi proxy enable 8080
```

Wi-Fi 네트워크 프록시 비활성화

```sh
x mac wifi proxy disable
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x mac wifi proxy status](#x-mac-wifi-proxy-status) | 현재 Wi-Fi 네트워크 프록시 상태 보기 |
| [x mac wifi proxy enable](#x-mac-wifi-proxy-enable) | Wi-Fi 네트워크 프록시 활성화 후 프록시 서버 및 포트 설정 |
| [x mac wifi proxy disable](#x-mac-wifi-proxy-disable) | Wi-Fi 네트워크 프록시 비활성화 |


### x mac wifi proxy status

현재 Wi-Fi 네트워크 프록시 상태 보기


- **사용법**:

```sh
x mac wifi proxy status
```

### x mac wifi proxy enable

Wi-Fi 네트워크 프록시 활성화 후 프록시 서버 및 포트 설정


- **사용법**:

```sh
x mac wifi proxy enable <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 프록시 서버와 포트는 &lt;server ip&gt;:&lt;port&gt; 형식 또는 &lt;port&gt; 만 입력해야 합니다 |


### x mac wifi proxy disable

Wi-Fi 네트워크 프록시 비활성화


- **사용법**:

```sh
x mac wifi proxy disable
```