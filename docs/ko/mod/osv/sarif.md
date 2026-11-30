---
url: /ko/mod/osv/sarif.md
---
# x osv sarif

osv-scanner로 시스템에 설치된 패키지나 로컬 프로젝트의 종속성을 검사하고 통합 SARIF 보고서를 생성합니다

## 예시

apt로 설치된 패키지를 검사하고 통합 SARIF 보고서를 생성합니다

```sh
x osv sarif dpkg
```

지정된 디렉터리의 npm 프로젝트 종속성을 검사하고 통합 SARIF 보고서를 생성합니다

```sh
x osv sarif npm project/dir/
```

지정된 디렉터리의 pip 프로젝트 종속성을 검사하고 통합 SARIF 보고서를 JSON 형식으로 생성합니다

```sh
x osv sarif pip project/dir/ --json
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x osv sarif auto](#x-osv-sarif-auto) | 시스템 및 프로젝트 취약점을 자동으로 검사 (현재는 pip 및 npm 프로젝트의 자동 검사만 지원) |
| [x osv sarif dpkg](#x-osv-sarif-dpkg) | dpkg 패키지 검사 |
| [x osv sarif apk](#x-osv-sarif-apk) | apk 패키지 검사 |
| [x osv sarif docker](#x-osv-sarif-docker) | Docker 이미지 검사 |
| [x osv sarif pip](#x-osv-sarif-pip) | pip 프로젝트 검사 |
| [x osv sarif npm](#x-osv-sarif-npm) | npm 프로젝트 검사 |


### x osv sarif auto

시스템 및 프로젝트 취약점을 자동으로 검사 (현재는 pip 및 npm 프로젝트의 자동 검사만 지원)


- **사용법**:

```sh
x osv sarif auto
```

### x osv sarif dpkg

dpkg 패키지 검사


- **사용법**:

```sh
x osv sarif dpkg
```

### x osv sarif apk

apk 패키지 검사


- **사용법**:

```sh
x osv sarif apk
```

### x osv sarif docker

Docker 이미지 검사


- **사용법**:

```sh
x osv sarif docker [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Docker 이미지 이름 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--all` | 모든 Docker 이미지 검사 |


### x osv sarif pip

pip 프로젝트 검사


- **사용법**:

```sh
x osv sarif pip [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 프로젝트 경로 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--yml` | YAML 형식으로 출력 |
| `--json` | JSON 형식으로 출력 |
| `--csv` | CSV 형식으로 출력 |


### x osv sarif npm

npm 프로젝트 검사


- **사용법**:

```sh
x osv sarif npm [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 프로젝트 경로 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--yml` | YAML 형식으로 출력 |
| `--json` | JSON 형식으로 출력 |
| `--csv` | CSV 형식으로 출력 |
