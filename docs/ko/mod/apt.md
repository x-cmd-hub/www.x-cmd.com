---
url: /ko/mod/apt.md
---
# x apt

Debian/Ubuntu apt 명령 확장 도구.

대화형 UI, 미러 관리, 프록시 설정, 취약점 스캔 등을 제공합니다.

sudo 권한이 필요한 명령을 감싸서 일관된 `x apt <subcmd>` 형식을 보장합니다.

## 예시

대화형 앱을 사용하여 사용 가능한 모든 패키지 검색

```sh
x apt
```

apt 미러 소스를 칭화대학교 미러(TUNA)로 설정

```sh
x apt mirror set tuna
```

사용 가능한 미러 소스 목록 표시

```sh
x apt mirror ls
```

apt를 사용하여 curl 설치

```sh
x apt install curl
```

OSV-Scanner를 사용하여 설치된 소프트웨어 패키지 의존성에서 기존 취약점을 확인

```sh
x apt osv
```

사용 가능한 패키지 목록 업데이트

```sh
x apt update
```

## 사용법

```sh
x apt [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `apt` 하위 명령 또는 옵션을 확장 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x apt osv](/ko/mod/apt/osv.md) | OSV-Scanner를 사용하여 설치된 소프트웨어 패키지 의존성에서 기존 취약점을 확인 |
| [x apt mirror](/ko/mod/apt/mirror.md) | Debian/Ubuntu용 apt 미러를 설정 |
| [x apt proxy](/ko/mod/apt/proxy.md) | apt가 현재 사용하는 프록시 표시 또는 변경 |
| [x apt fz](/ko/mod/apt/fz.md) | fzf를 대화형 UI로 사용하여 설치할 애플리케이션을 선택 |
| [x apt install](/ko/mod/apt/install.md) | 소프트웨어 또는 애플리케이션 설치 |
| [x apt ls](/ko/mod/apt/ls.md) | 설치된 소프트웨어 목록 표시 |
| [x apt la](/ko/mod/apt/la.md) | 설치 가능한 소프트웨어 목록 표시 (`x apt ls -A`와 동일) |
