---
url: /ko/mod/apk.md
---
# x apk

Alpine Package Keeper(apk) 명령 확장 도구.

대화형 UI, 미러 관리, 프록시 설정, 취약점 검사 등을 제공합니다.

## 예시

대화형 앱을 사용하여 사용 가능한 모든 패키지 검색

```sh
x apk
```

apk 미러 소스를 칭화대학교 미러(TUNA)로 설정

```sh
x apk mirror set tuna
```

사용 가능한 미러 소스 나열

```sh
x apk mirror ls
```

apk를 사용하여 curl 설치

```sh
x apk install curl
```

OSV-Scanner를 사용하여 설치된 소프트웨어 패키지 의존성의 기존 취약점을 검사

```sh
x apk osv
```

사용 가능한 패키지 목록 업데이트

```sh
x apk update
```

## 사용법

```sh
x apk [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `apk` 하위 명령이나 옵션을 확장 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x apk osv](/ko/mod/apk/osv.md) | OSV-Scanner를 사용하여 설치된 소프트웨어 패키지 의존성의 기존 취약점을 검사 |
| [x apk mirror](/ko/mod/apk/mirror.md) | debian/ubuntu용 apk 미러를 설정 |
| [x apk proxy](/ko/mod/apk/proxy.md) | apk가 현재 사용하는 프록시를 표시하거나 변경 |
| [x apk install](/ko/mod/apk/install.md) | 소프트웨어 도구 설치 (대화형 환경에서는 기본적으로 대화형 APP 사용) |
| [x apk fz](/ko/mod/apk/fz.md) | 설치할 애플리케이션을 선택하기 위해 fzf를 대화형 UI로 사용 |
| [x apk ls](/ko/mod/apk/ls.md) | 설치된 소프트웨어 나열 |
| [x apk la](/ko/mod/apk/la.md) | 설치 가능한 소프트웨어 나열 |
