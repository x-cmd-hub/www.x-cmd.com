---
url: /ko/mod/dnf.md
---
# x dnf

dnf 명령 기능 개선

## 예시

대화형 앱을 사용하여 사용 가능한 모든 패키지 검색

```sh
x dnf
```

dnf의 미러 소스를 Aliyun 미러로 설정

```sh
x dnf mirror set ali
```

사용 가능한 미러 소스 목록 표시

```sh
x dnf mirror ls
```

dnf를 사용하여 curl 설치

```sh
x dnf install curl
```

dnf가 사용하는 프록시 설정

```sh
x dnf proxy use http://127.0.0.0:8888
```
## 소개



dnf 모듈의 목표는 명령줄에서 dnf 를 사용할 때의 경험을 개선하는 것입니다. 주로 아래와 같은 형태로 나타납니다:


1. 인터랙티브 UI:
    - 소프트웨어 패키지 설치용 시스템 지원 인터랙티브 목록을 제공해, 사용자가 패키지를 편하게 찾고 입력 실수를 줄일 수 있게 합니다.
    - 선택한 패키지에 대해 사용자는 설치, 재설치, 정보 보기 등의 동작을 고를 수 있습니다.
2. 미러 소스 교체: `dnf mirror` 명령으로 적합한 dnf 미러 소스를 빠르게 교체할 수 있어, 번거로운 설정 과정을 단순화하고, 소프트웨어 패키지 다운로드 속도를 높여 줍니다. (현재는 Fedora 와 CentOS 만 지원하며, 앞으로 배포판을 더 지원할 예정입니다.)
3. 프록시 사용: proxy 명령을 제공해 dnf 프록시 설정을 더 유연하게 관리할 수 있게 합니다.
4. root 권한이 필요한 명령은 sudo 모듈로 감싸서 sudo 접두어를 쓰지 않아도 되게 했고, 모든 명령 형식이 `x dnf {subcmd}` 을 따르도록 했습니다. 물론 root 가 아닌 사용자가 이 명령을 실행할 때는 여전히 sudo 비밀번호를 입력해야 합니다.

## 사용법

```sh
x dnf [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `dnf` 하위 명령이나 옵션을 확장 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x dnf fz](/ko/mod/dnf/fz.md) | fzf를 대화형 UI로 사용하여 설치할 애플리케이션 선택 |
| [x dnf install](/ko/mod/dnf/install.md) | dnf를 사용하여 애플리케이션 설치 |
| [x dnf mirror](/ko/mod/dnf/mirror.md) | debian/ubuntu 용 dnf 미러 설정 |
| [x dnf proxy](/ko/mod/dnf/proxy.md) | dnf가 현재 사용하는 프록시를 표시하거나 변경 |
