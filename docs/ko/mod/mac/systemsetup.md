---
url: /ko/mod/mac/systemsetup.md
---
# x mac systemsetup

시스템 설정

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x mac systemsetup report](#x-mac-systemsetup-report) | 현재 시간대, 부팅 디스크, 원격 액세스 상태 등을 포함한 시스템 설정 보고서를 표시합니다 |
| [x mac systemsetup time](#x-mac-systemsetup-time) | 시스템 시간을 조회하거나 설정합니다 |
| [x mac systemsetup date](#x-mac-systemsetup-date) | 시스템 날짜를 조회하거나 설정합니다 |
| [x mac systemsetup timezone](#x-mac-systemsetup-timezone) | 현재 시간대를 조회하거나 설정합니다 |
| [x mac systemsetup startupdisk](#x-mac-systemsetup-startupdisk) | 부팅 디스크를 조회하거나 설정합니다 |
| [x mac systemsetup attr](#x-mac-systemsetup-attr) | 시스템 속성을 조회하거나 설정합니다 |


### x mac systemsetup report

현재 시간대, 부팅 디스크, 원격 액세스 상태 등을 포함한 시스템 설정 보고서를 표시합니다


- **사용법**:

```sh
x mac systemsetup|ss report
```

### x mac systemsetup time

시스템 시간을 조회하거나 설정합니다


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x mac systemsetup time get](#x-mac-systemsetup-time-get) | 시스템 시간 조회 |
| [x mac systemsetup time set](#x-mac-systemsetup-time-set) | 시스템 시간 설정 |


### x mac systemsetup time get

시스템 시간 조회


- **사용법**:

```sh
x mac systemsetup|ss time get
```

### x mac systemsetup time set

시스템 시간 설정


- **사용법**:

```sh
x mac systemsetup|ss time set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 시간 (hh:mm:ss) |


### x mac systemsetup date

시스템 날짜를 조회하거나 설정합니다


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x mac systemsetup date get](#x-mac-systemsetup-date-get) | 시스템 날짜 조회 |
| [x mac systemsetup date set](#x-mac-systemsetup-date-set) | 시스템 날짜 설정 |


### x mac systemsetup date get

시스템 날짜 조회


- **사용법**:

```sh
x mac systemsetup|ss date get
```

### x mac systemsetup date set

시스템 날짜 설정


- **사용법**:

```sh
x mac systemsetup|ss date set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 날짜 (mm:dd:yy) |


### x mac systemsetup timezone

현재 시간대를 조회하거나 설정합니다


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x mac systemsetup timezone ls](#x-mac-systemsetup-timezone-ls) | 시스템이 지원하는 시간대를 나열합니다 |
| [x mac systemsetup timezone get](#x-mac-systemsetup-timezone-get) | 시스템이 사용하는 시간대를 조회합니다 |
| [x mac systemsetup timezone set](#x-mac-systemsetup-timezone-set) | 시스템이 사용하는 시간대를 설정합니다 |


### x mac systemsetup timezone ls

시스템이 지원하는 시간대를 나열합니다


- **사용법**:

```sh
x mac systemsetup|ss timezone|tz ls
```

### x mac systemsetup timezone get

시스템이 사용하는 시간대를 조회합니다


- **사용법**:

```sh
x mac systemsetup|ss timezone|tz get
```

### x mac systemsetup timezone set

시스템이 사용하는 시간대를 설정합니다


- **사용법**:

```sh
x mac systemsetup|ss timezone|tz set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 시간대 |


### x mac systemsetup startupdisk

부팅 디스크를 조회하거나 설정합니다


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x mac systemsetup startupdisk ls](#x-mac-systemsetup-startupdisk-ls) | 사용 가능한 모든 부팅 디스크를 나열합니다 |
| [x mac systemsetup startupdisk get](#x-mac-systemsetup-startupdisk-get) | 시스템이 사용하는 부팅 디스크 경로를 조회합니다 |
| [x mac systemsetup startupdisk set](#x-mac-systemsetup-startupdisk-set) | 시스템이 사용하는 부팅 디스크 경로를 설정합니다 |


### x mac systemsetup startupdisk ls

사용 가능한 모든 부팅 디스크를 나열합니다


- **사용법**:

```sh
x mac systemsetup|ss startupdisk|sdisk ls
```

### x mac systemsetup startupdisk get

시스템이 사용하는 부팅 디스크 경로를 조회합니다


- **사용법**:

```sh
x mac systemsetup|ss startupdisk|sdisk get
```

### x mac systemsetup startupdisk set

시스템이 사용하는 부팅 디스크 경로를 설정합니다


- **사용법**:

```sh
x mac systemsetup|ss startupdisk|sdisk set <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 부팅 디스크 경로 |


### x mac systemsetup attr

시스템 속성을 조회하거나 설정합니다


- **예시**:

절전 모드로 진입하기 전 컴퓨터의 유휴 시간을 조회합니다

```sh
x mac ss attr sleep
```

컴퓨터가 절전 모드로 진입하기 전 유휴 시간을 2분으로 설정합니다

```sh
x mac ss attr sleep 2
```

- **사용법**:

```sh
x mac systemsetup|ss attr <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 시스템 속성<br>`networktime` &#124; `wakeon-net` &#124; `wakeon-modem` &#124; `restart-freeze` &#124; `restart-powerfailure` ... |
| `#2` | 속성 값 |
