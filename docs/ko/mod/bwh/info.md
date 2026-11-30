---
url: /ko/mod/bwh/info.md
---
# x bwh info

VPS에 대한 자세한 정보를 표시합니다.

## 예시

VPS 정보를 가져와 터미널에 출력하기

```sh
x bwh info get
```

실행 중인 VPS 정보 보기

```sh
x bwh info live
```

현재 사용 중인 VPS 시스템 정보 및 선택적으로 설치된 시스템 정보를 가져오기

```sh
x bwh info availableos
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x bwh info get](#x-bwh-info-get) | VPS 정보 가져오기 |
| [x bwh info live](#x-bwh-info-live) | 실행 중인 VPS 정보 보기 |
| [x bwh info availableos](#x-bwh-info-availableos) | 설치된 및 사용 가능한 VPS 시스템 정보 가져오기 |
| [x bwh info auditlog](#x-bwh-info-auditlog) | KiwiVM의 Audit Log 아래에 표시되는 상세한 감사 로그 배열을 반환합니다. |
| [x bwh info ratelimit](#x-bwh-info-ratelimit) | 짧은 시간에 너무 많은 API 호출을 수행하면 KiwiVM API가 몇 분 동안 요청을 버리기 시작할 수 있습니다. 이 호출을 통해 이를 모니터링할 수 있습니다. |
| [x bwh info rawusagestats](#x-bwh-info-rawusagestats) | KiwiVM의 Detailed Statistics 아래에 표시되는 상세한 사용 통계 2차원 배열을 반환합니다. |
| [x bwh info suspensiondetails](#x-bwh-info-suspensiondetails) | 서비스 중단 관련 정보를 가져옵니다. |
| [x bwh info brief](#x-bwh-info-brief) | 데이터 사용량 및 다음 초기화 시간에 대한 간략한 보고 |


### x bwh info get

VPS 정보 가져오기


- **사용법**:

```sh
x bwh info get
```

### x bwh info live

실행 중인 VPS 정보 보기


- **사용법**:

```sh
x bwh info live
```

### x bwh info availableos

설치된 및 사용 가능한 VPS 시스템 정보 가져오기


- **사용법**:

```sh
x bwh info availableos
```

### x bwh info auditlog

KiwiVM의 Audit Log 아래에 표시되는 상세한 감사 로그 배열을 반환합니다.


- **사용법**:

```sh
x bwh info auditlog
```

### x bwh info ratelimit

짧은 시간에 너무 많은 API 호출을 수행하면 KiwiVM API가 몇 분 동안 요청을 버리기 시작할 수 있습니다. 이 호출을 통해 이를 모니터링할 수 있습니다.


- **사용법**:

```sh
x bwh info ratelimit
```

### x bwh info rawusagestats

KiwiVM의 Detailed Statistics 아래에 표시되는 상세한 사용 통계 2차원 배열을 반환합니다.


- **사용법**:

```sh
x bwh info rawusagestats
```

### x bwh info suspensiondetails

서비스 중단 관련 정보를 가져옵니다.


- **사용법**:

```sh
x bwh info suspensiondetails
```

### x bwh info brief

데이터 사용량 및 다음 초기화 시간에 대한 간략한 보고


- **사용법**:

```sh
x bwh info brief
```