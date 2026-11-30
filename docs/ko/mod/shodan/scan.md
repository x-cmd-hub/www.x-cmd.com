---
url: /ko/mod/shodan/scan.md
---
# x shodan scan

스캔 관리

## 예시

생성된 모든 스캔 목록을 대화형 UI로 표시

```sh
x shodan scan ls
```

생성된 모든 스캔 목록을 터미널 테이블로 표시

```sh
x shodan scan ll
```

제공된 ID를 기준으로 스캔 정보를 가져옵니다.

```sh
x shodan scan info <scan ID>
```

Shodan이 인터넷에서 크롤링 중인 모든 포트 나열

```sh
x shodan scan port
```

Shodan을 통한 온디맨드 인터넷 스캔에 사용할 수 있는 모든 프로토콜 나열

```sh
x shodan scan protocol
```

IP 주소 8.8.8.8 및 1.1.1.1의 53/dns-udp 및 443/https 포트 정보를 가져옵니다.

```sh
x shodan scan create 8.8.8.8 1.1.1.1=53/dns-udp,443/https
```

Shodan을 사용하여 인터넷의 443 포트 및 https 프로토콜을 크롤링

```sh
x shodan scan add --protocol https --port 443
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x shodan scan ls](#x-shodan-scan-ls) | 생성된 모든 스캔 목록을 대화형 UI로 표시 |
| [x shodan scan ll](#x-shodan-scan-ll) | 생성된 모든 스캔 목록을 터미널 테이블로 표시 |
| [x shodan scan port](#x-shodan-scan-port) | Shodan이 인터넷에서 크롤링 중인 모든 포트 나열 |
| [x shodan scan protocol](#x-shodan-scan-protocol) | Shodan을 통한 온디맨드 인터넷 스캔에 사용할 수 있는 모든 프로토콜 나열 |
| [x shodan scan info](#x-shodan-scan-info) | 제공된 ID를 기준으로 스캔 정보를 가져옵니다. |
| [x shodan scan create](#x-shodan-scan-create) | Shodan에 IP 또는 네트워크 블록 크롤링을 요청 |
| [x shodan scan add](#x-shodan-scan-add) | Shodan을 사용하여 인터넷의 특정 포트와 프로토콜을 크롤링 |


### x shodan scan ls

생성된 모든 스캔 목록을 대화형 UI로 표시


- **사용법**:

```sh
x shodan scan ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--json` | 원시 JSON 데이터 출력 |
| `--csv` | 원시 CSV 데이터 출력 |
| `--app` | 대화형 UI로 데이터 표시 |


### x shodan scan ll

생성된 모든 스캔 목록을 터미널 테이블로 표시


- **사용법**:

```sh
x shodan scan ll
```

### x shodan scan port

Shodan이 인터넷에서 크롤링 중인 모든 포트 나열


- **사용법**:

```sh
x shodan scan port
```

### x shodan scan protocol

Shodan을 통한 온디맨드 인터넷 스캔에 사용할 수 있는 모든 프로토콜 나열


- **사용법**:

```sh
x shodan scan protocol
```

### x shodan scan info

제공된 ID를 기준으로 스캔 정보를 가져옵니다.


- **사용법**:

```sh
x shodan scan info
```

### x shodan scan create

Shodan에 IP 또는 네트워크 블록 크롤링을 요청


- **사용법**:

```sh
x shodan scan create <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | IP 주소를 제공하세요 |


### x shodan scan add

Shodan을 사용하여 인터넷의 특정 포트와 프로토콜을 크롤링


- **사용법**:

```sh
x shodan scan add [OPTIONS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--protocol` |  | 포트를 조회할 때 사용할 프로토콜 이름 |
| `--port` |  | Shodan이 인터넷을 크롤링해야 할 포트. |
