---
url: /ko/mod/osv.md
---
# x osv

`osv` 모듈은 OSV(Open Source Vulnerabilities) 프로젝트의 CLI입니다. 주로 오픈소스 취약점 정보를 얻고 취약점 스캐너 도구를 통합하여 개발자와 사용자가 소프트웨어 보안 문제를 더 잘 해결하도록 돕는 데 사용됩니다.

OSV는 Google이 시작한 오픈소스 프로젝트로, 통합되고 접근하기 쉬운 오픈소스 취약점 데이터베이스를 제공하는 것을 목표로 합니다. 공식 웹사이트는 https://osv.dev 입니다.

## 예시

지정된 취약점 ID의 정보를 가져오기 ( osv-*, cve-* 등, 대소문자를 구분하지 않음 )

```sh
x osv osv-2020-111
```

osv-scanner로 시스템에 설치된 패키지나 로컬 프로젝트의 종속성을 검사하고 통합 SARIF 보고서를 생성합니다

```sh
x osv sarif
```

지정된 디렉터리의 pip 프로젝트 종속성을 검사하고 통합 SARIF 보고서를 JSON 형식으로 생성합니다

```sh
x osv sarif pip --json "<project dir>"
```

지정된 소프트웨어 버전의 취약점 조회

```sh
x osv q -p jq -v 1.7.1
```

지정된 소프트웨어의 취약점 조회

```sh
x osv q -p OSS-Fuzz,jq
```

OSV-2020-111의 취약점 정보를 가져와 JSON 형식으로 출력합니다.

```sh
x osv vuln --json OSV-2020-111
```

osv.dev 사이트에서 git 관련 취약점을 검색합니다.

```sh
x osv : git
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x osv ls](/ko/mod/osv/ls.md) | 모든 Cloud Storage 나열 |
| [x osv q](/ko/mod/osv/q.md) | 지정된 패키지와 버전의 취약점 조회 |
| [x osv eco](/ko/mod/osv/eco.md) | OSV가 지원하는 생태계 나열 |
| [x osv scanner](/ko/mod/osv/scanner.md) | osv-scanner로 취약점 검사 |
| [x osv sarif](/ko/mod/osv/sarif.md) | osv-scanner로 시스템에 설치된 패키지나 로컬 프로젝트의 종속성을 검사하고 통합 SARIF 보고서를 생성합니다 |
| [x osv vuln](/ko/mod/osv/vuln.md) | 지정된 취약점 ID의 정보를 가져오기 |
| [x osv ddgo](/ko/mod/osv/ddgo.md) | osv.dev 사이트에서 지정된 내용을 검색 |
| [x osv ddgoai](/ko/mod/osv/ddgoai.md) | osv.dev 사이트에서 특정 콘텐츠를 검색하고 AI로 요약합니다 |
