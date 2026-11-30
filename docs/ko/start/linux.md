---
url: /ko/start/linux.md
---

# Linux와 MacOS

🎯 이 문서는 `MacOS` 시스템과 `Ubuntu`, `Debian`, `Fedora`, `Alpine` 같은 Linux 배포판에 `x-cmd`를 설치하는 방법을 설명합니다.

설치가 끝나면 [시작하기 가이드](/ko/start/get-started.md)를 읽어 보세요 ~ 이 가이드는 자동 완성, 테마 커스터마이징, 모듈 관리, 패키지 관리를 포함해 x-cmd의 핵심 기능을 빠르게 익히게 도와 줍니다.

## POSIX Shell에 설치하기

POSIX 호환 shell(`bash`, `zsh`, `ash`, `dash` 같은 것)을 사용한다면 아래 명령어를 그대로 실행해 설치할 수 있습니다.

::: code-group

```sh [curl]
eval "$(curl https://get.x-cmd.com)"
```

```sh [wget]
eval "$(wget -O- https://get.x-cmd.com)"
```

:::

## 비POSIX Shell에 설치하기

### 권장 방법

x-cmd를 시스템 shell(예: bash)에 먼저 설치한 뒤 대상 비POSIX Shell 지원을 활성화하는 것을 권장합니다:

```bash
# 먼저 x-cmd 설치
eval "$(curl https://get.x-cmd.com)"

# fish 지원 활성화
x fish --setup

# rc 파일을 다시 불러오도록 fish를 다시 열기
fish
```

### 비POSIX Shell에 직접 설치하기

```bash
## x-cmd 설치
curl https://get.x-cmd.com | sh -i

## fish shell용 x-cmd 지원 활성화
~/.x-cmd.root/bin/x-cmd fish --setup
```

### 관련 shell 주제 문서

- [fish](/ko/start/fish.md)
- [elvish](/ko/start/elvish.md)
- [nushell](/ko/start/nushell.md)
- [xonsh](/ko/start/xonsh.md)
- [tcsh](/ko/start/tcsh.md)

## Linux 컨테이너 환경에 설치하기

`CentOS`, `Fedora`와 `curl`이나 `wget`이 미리 들어 있는 Linux 배포판에서는 위에서 설명한 방법을 그대로 쓸 수 있습니다.

### 최소 컨테이너 환경에 대한 특별 처리

어떤 최소 Linux 컨테이너에는 필요한 도구가 없을 수 있습니다:

- `Debian` 기반 컨테이너(`Debian`, `Ubuntu` 등)는 기본적으로 `wget`과 `curl`이 없습니다
- `Alpine` 컨테이너에는 `wget`이 내장되어 있지만 초기 버전은 `https`를 지원하지 않을 수 있습니다

그래서 `docker cp`를 이용한 설치 방법을 제공합니다:

```bash
# 방법 1: 새 컨테이너를 실행하고 x-cmd 설치
x docker run -x -it <container name or id>

# 방법 2: 기존 컨테이너에 x-cmd 설치
x docker setup <container name or id>
```

- 참고: [docker 모듈](/ko/mod/docker.md)

## SSH를 통한 설치

:::warning
TODO: 보완 예정
:::
