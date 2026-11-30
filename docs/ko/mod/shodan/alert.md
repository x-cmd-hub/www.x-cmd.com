---
url: /ko/mod/shodan/alert.md
---
# x shodan alert

알림 관리

## 예시

네트워크 알림의 세부 정보를 확인하는 대화형 UI

```sh
x shodan alert ls
```

네트워크 알림의 세부 정보를 확인하는 터미널 표

```sh
x shodan alert ll
```

알림 ID를 기준으로 알림 삭제

```sh
x shodan alert rm <alert ID>
```

알림에 연결된 IP 주소를 1.1.1.1 로 변경

```sh
x shodan alert edit <alert ID> 1.1.1.1
```

네트워크 알림의 세부 정보 가져오기

```sh
x shodan alert info <alert ID>
```

대상 호스트 8.8.8.8 에 대해 "google" 이라는 이름의 Shodan 알림을 만듭니다. 알림은 300초 후 만료됩니다

```sh
x shodan alert create google 8.8.8.8 --expire 300
```

사용 가능한 트리거 이름, 일치 규칙 및 설명 보기

```sh
x shodan alert trigger ls
```

터미널 표로 데이터 표시

```sh
x shodan alert trigger ll
```

지정된 트리거를 지정된 &lt;Alert ID&gt; 에 추가합니다. 이 트리거는 대상 호스트 8.8.8.8 의 포트 22를 모니터링합니다.

```sh
x shodan alert trigger add <Alert ID> <trigger name> 8.8.8.8:22
```

&lt;trigger name&gt; 이(가) 감지되면 알림을 발생시킵니다

```sh
x shodan alert trigger enable <Alert ID> <trigger name>
```

화이트리스트에서 제거; 지정된 트리거에 대한 알림 수신을 다시 시작합니다

```sh
x shodan alert trigger rm <Alert ID> <trigger name>
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x shodan alert ls](#x-shodan-alert-ls) | 네트워크 알림의 세부 정보를 확인하는 대화형 UI |
| [x shodan alert ll](#x-shodan-alert-ll) | 네트워크 알림의 세부 정보를 확인하는 터미널 표 |
| [x shodan alert info](#x-shodan-alert-info) | 네트워크 알림의 세부 정보 가져오기 |
| [x shodan alert create](#x-shodan-alert-create) | 네트워크 범위를 모니터링할 알림 생성 |
| [x shodan alert rm](#x-shodan-alert-rm) | 알림 삭제 |
| [x shodan alert edit](#x-shodan-alert-edit) | 알림에서 모니터링되는 네트워크 편집 |
| [x shodan alert trigger](#x-shodan-alert-trigger) | 트리거 관리 |


### x shodan alert ls

네트워크 알림의 세부 정보를 확인하는 대화형 UI


- **사용법**:

```sh
x shodan alert ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--json` | 원시 JSON 데이터 출력 |
| `--csv` | 원시 CSV 데이터 출력 |
| `--app` | 대화형 UI로 데이터 표시 |


### x shodan alert ll

네트워크 알림의 세부 정보를 확인하는 터미널 표


- **사용법**:

```sh
x shodan alert ll
```

### x shodan alert info

네트워크 알림의 세부 정보 가져오기


- **사용법**:

```sh
x shodan alert info [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 알림 ID |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--json` | 원시 JSON 데이터 출력 |
| `--csv` | 원시 CSV 데이터 출력 |
| `--app` | 터미널 표로 데이터 표시 |


### x shodan alert create

네트워크 범위를 모니터링할 알림 생성


- **사용법**:

```sh
x shodan alert create [FLAGS] <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 알림 이름 |
| `#2` | IP 주소 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--expire` | 알림이 활성화될 초 수 |
| `--json` | 원시 JSON 데이터 출력 |
| `--app` | YAML 형식으로 데이터 표시 |


### x shodan alert rm

알림 삭제


- **사용법**:

```sh
x shodan alert rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 알림 ID |


### x shodan alert edit

알림에서 모니터링되는 네트워크 편집


- **사용법**:

```sh
x shodan alert edit|ed [FLAGS] <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 알림 ID |
| `#2` | IP 주소 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--json` | 원시 JSON 데이터 출력 |
| `--app` | 트리거와 일치할 때 지정된 서비스를 무시합니다 |


### x shodan alert trigger

트리거 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x shodan alert trigger add](#x-shodan-alert-trigger-add) | 화이트리스트에 추가; 트리거와 일치할 때 지정된 서비스를 무시합니다. |
| [x shodan alert trigger rm](#x-shodan-alert-trigger-rm) | 화이트리스트에서 제거; 지정된 트리거에 대한 알림 수신을 다시 시작합니다 |
| [x shodan alert trigger enable](#x-shodan-alert-trigger-enable) | 트리거 활성화; 지정된 트리거 조건이 충족되면 알림 수신 |
| [x shodan alert trigger disable](#x-shodan-alert-trigger-disable) | 트리거 비활성화; 지정된 트리거에 대한 알림 수신 중지 |
| [x shodan alert trigger ls](#x-shodan-alert-trigger-ls) | 사용 가능한 트리거 목록 가져오기 |
| [x shodan alert trigger ll](#x-shodan-alert-trigger-ll) | 터미널 표로 데이터 표시 |


### x shodan alert trigger add

화이트리스트에 추가; 트리거와 일치할 때 지정된 서비스를 무시합니다.


- **사용법**:

```sh
x shodan alert trigger add <#1> <#2> <#3>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 알림 ID |
| `#2` | 트리거 이름 |
| `#3` | "ip:포트" 형식으로 지정한 서비스 (예: "1.1.1.1:80") |


### x shodan alert trigger rm

화이트리스트에서 제거; 지정된 트리거에 대한 알림 수신을 다시 시작합니다


- **사용법**:

```sh
x shodan alert trigger rm <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 알림 ID |
| `#2` | 트리거 이름 |


### x shodan alert trigger enable

트리거 활성화; 지정된 트리거 조건이 충족되면 알림 수신


- **사용법**:

```sh
x shodan alert trigger enable <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 알림 ID |
| `#2` | 트리거 이름 |


### x shodan alert trigger disable

트리거 비활성화; 지정된 트리거에 대한 알림 수신 중지


- **사용법**:

```sh
x shodan alert trigger disable <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 알림 ID |
| `#2` | 트리거 이름 |


### x shodan alert trigger ls

사용 가능한 트리거 목록 가져오기


- **사용법**:

```sh
x shodan alert trigger ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--json` | 원시 JSON 데이터 출력 |
| `--csv` | 원시 CSV 데이터 출력 |
| `--app` | 대화형 UI로 데이터 표시 |


### x shodan alert trigger ll

터미널 표로 데이터 표시


- **사용법**:

```sh
x shodan alert trigger ll
```