---
url: /ko/mod/osv/cookbook-1.md
---

# x osv - 오픈소스 취약점 스캔 및 조회 도구

`x osv` 모듈은 OSV(Open Source Vulnerabilities) 프로젝트와 상호작용하기 위한 명령줄 도구입니다. OSV 프로젝트는 통일되고 접근하기 쉬운 오픈소스 소프트웨어 취약점 데이터베이스를 제공하는 것을 목표로 하며, 공식 웹사이트는 [https://osv.dev](https://osv.dev)입니다. `x osv`는 개발자와 사용자가 오픈소스 취약점 정보를 쉽게 얻도록 돕고, 취약점 스캔 도구를 통합해 소프트웨어 보안 문제를 더 나은 해결에 도움이 됩니다.

::: tip
OSV는 PyPI, npm, Go 등 여러 생태계를 지원하는 오픈소스 취약점 데이터베이스입니다.
:::

## 취약점 정보 조회하기

`x osv q` 명령은 주어진 패키지와 버전의 취약점을 조회하는 데 쓰입니다. 패키지 이름(`-p` 또는 `--pkg`), 버전 번호(`-v` 또는 `--version`), 커밋 해시(`-c` 또는 `--commit`)를 지정해 조회할 수 있습니다.

```bash
# jq 버전 1.7.1의 취약점 조회
x osv q -p jq -v 1.7.1

# OSS-Fuzz와 jq의 취약점 조회
x osv q -p OSS-Fuzz,jq

# 특정 커밋의 취약점 조회
x osv q -c 6879efc2c1596d11a6a6ad296f80063b558d5e0f
```

## 취약점 상세 정보 얻기

`x osv vuln` 명령은 특정 취약점 ID의 상세 정보를 얻는 데 쓰입니다. 취약점 ID(예: `OSV-2020-111`, 대소문자 구분 없음)를 직접 입력하면 되고, `--json`이나 `--yml` 파라미터로 출력 형식을 지정할 수 있습니다.

```bash
# OSV-2020-111의 취약점 정보 얻기
x osv vuln OSV-2020-111

# OSV-2020-111의 취약점 정보를 JSON 형식으로 출력
x osv vuln --json OSV-2020-111
```

## 지원되는 생태계 나열하기

`x osv eco` 명령은 OSV가 지원하는 모든 생태계를 나열합니다.

```bash
x osv eco
```

## osv-scanner로 취약점 스캔하기

`x osv scanner` 명령은 `osv-scanner` 도구를 사용해 프로젝트 디렉터리, 파일 등 다양한 대상의 의존성을 스캔하고 결과를 OSV 데이터베이스와 대조합니다.

```bash
# 프로젝트 디렉터리의 의존성 스캔
x osv scanner project/dir/

# 특정 파일 스캔(예: requirements.txt, package-lock.json)
x osv scanner --lockfile requirements.txt
```

::: info
`osv scanner fix` 명령(실험 기능)은 매니페스트와/또는 lockfile의 취약점을 스캔해 수정책을 제안합니다
:::

## SARIF 리포트 생성하기

`x osv sarif` 명령은 `osv-scanner`로 시스템에 설치된 패키지나 로컬 프로젝트 의존성을 스캔해 통합 SARIF(Static Analysis Results Interchange Format) 리포트를 생성합니다. 스캔할 패키지 매니저(`dpkg`, `apk`, `pip`, `npm`, `docker` 등)를 고르고 출력 형식(`--json`, `--yml`, `--csv` 등)을 지정할 수 있습니다.

```bash
# dpkg 패키지를 스캔하고 SARIF 리포트 생성
x osv sarif dpkg

# 지정한 디렉터리의 npm 프로젝트 의존성을 스캔해 JSON 형식 SARIF 리포트 생성
x osv sarif npm project/dir/ --json

# 지정한 디렉터리의 pip 프로젝트 의존성을 스캔해 SARIF 리포트 생성
x osv sarif pip project/dir/
```

::: tip
`x osv sarif auto` 명령(실험 기능)은 시스템과 프로젝트 취약점을 자동으로 스캔합니다(현재는 pip와 npm 프로젝트 자동 스캔만 지원)
:::

## osv.dev 웹사이트에서 검색하기

`x osv :` 명령(`:`을 접두사로 사용)은 osv.dev 웹사이트에서 지정한 내용을 검색합니다. `x osv ::` 명령(`::`을 접두사로 사용)은 osv.dev 웹사이트에서 지정한 내용을 검색하고 AI로 요약해 줍니다.

```bash
# osv.dev 웹사이트에서 "git" 관련 취약점 검색
x osv : git

# osv.dev 웹사이트에서 "git"을 검색하고 AI로 요약
x osv :: git
```

## 요약

`x osv`는 오픈소스 소프트웨어 취약점을 조회하고, 스캔하고, 분석하는 도구 세트를 완비해 제공합니다. 서로 다른 명령과 파라미터를 조합하면 프로젝트의 보안 문제를 효율적으로 관리하고 해결할 수 있습니다. 자세한 정보는 [https://x-cmd.com](https://x-cmd.com)을 방문해 보세요
