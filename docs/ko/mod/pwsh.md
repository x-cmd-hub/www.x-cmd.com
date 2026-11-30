---
url: /ko/mod/pwsh.md
---
# x pwsh

WSL2 또는 Git Bash 터미널에서 PowerShell을 호출하여 시스템, 프로세스, 디스크 관리를 포함한 올인원 Windows 관리 기능을 제공합니다

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x pwsh --repl](#x-pwsh-repl) | PowerShell 대화형 모드로 들어가기 |
| [x pwsh computer](#x-pwsh-computer) | 컴퓨터 상태 변경 |
| [x pwsh disk](#x-pwsh-disk) | 디스크 관리 |
| [x pwsh ip](#x-pwsh-ip) | IP 주소 관리 |
| [x pwsh log](#x-pwsh-log) | 시스템 로그 관리 |
| [x pwsh perf](#x-pwsh-perf) | 성능 관리 |
| [x pwsh part](#x-pwsh-part) | 디스크 파티션 관리 |
| [x pwsh path](#x-pwsh-path) | 시스템 경로 관리 |
| [x pwsh ps](#x-pwsh-ps) | 시스템 프로세스 관리 |
| [x pwsh service](#x-pwsh-service) | 시스템 백그라운드 서비스 관리 |
| [x pwsh kill](#x-pwsh-kill) | 실행 중인 프로세스 하나 이상 중지 |
| [x pwsh lsof](#x-pwsh-lsof) | 컴퓨터 정보 가져오기 |
| [x pwsh admin](#x-pwsh-admin) | 관리자 신원 사용 |
| [x pwsh setup](#x-pwsh-setup) | x-cmd를 PowerShell 환경에 주입합니다. Git Bash 환경에서만 사용할 수 있습니다 |


### x pwsh --repl

PowerShell 대화형 모드로 들어가기


- **사용법**:

```sh
x pwsh --repl
```

### x pwsh computer

컴퓨터 상태 변경


- **사용법**:

```sh
x pwsh computer
```

### x pwsh disk

디스크 관리


- **사용법**:

```sh
x pwsh disk
```

### x pwsh ip

IP 주소 관리


- **사용법**:

```sh
x pwsh ip [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-c`, `--csv` | IP 주소 정보를 CSV 데이터 형식으로 표시 |
| `-j`, `--json` | IP 주소 정보를 JSON 데이터 형식으로 표시 |
| `-l`, `--list` | IP 주소 정보를 목록 형식으로 표시 |


### x pwsh log

시스템 로그 관리


- **사용법**:

```sh
x pwsh log
```

### x pwsh perf

성능 관리


- **사용법**:

```sh
x pwsh perf
```

### x pwsh part

디스크 파티션 관리


- **사용법**:

```sh
x pwsh part
```

### x pwsh path

시스템 경로 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x pwsh path import](#x-pwsh-path-import) | WSL2 서브시스템 경로 정보 가져오기 |
| [x pwsh path ls](#x-pwsh-path-ls) | 디스크 파티션 정보 나열 |
| [x pwsh path gitbash](#x-pwsh-path-gitbash) | Git Bash의 bash.exe 경로 가져오기 |


### x pwsh path import

WSL2 서브시스템 경로 정보 가져오기


- **사용법**:

```sh
x pwsh path import|import2wsl
```

### x pwsh path ls

디스크 파티션 정보 나열


- **사용법**:

```sh
x pwsh path ls
```

### x pwsh path gitbash

Git Bash의 bash.exe 경로 가져오기


- **사용법**:

```sh
x pwsh path gitbash [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--unix` | Unix 스타일로 경로 출력 |
| `--windows` | Windows 스타일로 경로 출력 (기본값) |


### x pwsh ps

시스템 프로세스 관리


- **사용법**:

```sh
x pwsh ps
```

### x pwsh service

시스템 백그라운드 서비스 관리


- **사용법**:

```sh
x pwsh service
```

### x pwsh kill

실행 중인 프로세스 하나 이상 중지


- **사용법**:

```sh
x pwsh kill
```

### x pwsh lsof

컴퓨터 정보 가져오기


- **사용법**:

```sh
x pwsh lsof
```

### x pwsh admin

관리자 신원 사용


- **사용법**:

```sh
x pwsh admin
```

### x pwsh setup

x-cmd를 PowerShell 환경에 주입합니다. Git Bash 환경에서만 사용할 수 있습니다


- **사용법**:

```sh
x pwsh setup|--setup
```