---
url: /ko/start/shell.md
---

# POSIX 및 비POSIX shell에서의 X-CMD 런타임 모드

🎯 이 문서는 x-cmd가 `dash`, `bash`, `zsh`, `fish`, `nushell`, `elvish` 같은 shell에서 어떻게 동작하는지 설명합니다.

## POSIX Shell

x-cmd는 POSIX 호환 shell 문법을 써서 대부분의 시스템에서 가장 가볍고 효율적인 방식으로 동작합니다.

:::tip POSIX 표준에 대해
이 문서는 POSIX 표준의 세부 사양까지 파고들지 않고, 사용자가 이해하기 쉬운 설명으로 POSIX Shell과 비POSIX Shell을 구분합니다.
:::

개발 과정에서 x-cmd는 주류 POSIX Shell 구현의 공통점을 활용하려고 합니다. 예를 들어 `local` 키워드는 POSIX 표준에는 없지만 `KSH AJM 93`(ksh 변종)을 제외한 대부분의 POSIX Shell이 지원합니다. 그래서 엔지니어링 역량과 런타임 효율을 높이려고 x-cmd는 `local`을 널리 쓰며, KSH AJM 93에서 라이브러리로 동작하는 가능성은 포기했습니다.

## 두 가지 런타임 모드

::::ul
:::li 라이브러리 함수 모드
shell에서 x-cmd를 함수로 직접 실행합니다.

**장점:**
- **시작 오버헤드가 작음**: x-cmd 코드가 추가 프로세스를 띄우지 않고 현재 shell 프로세스에서 바로 실행됩니다
- **상태 공유가 편리함**: x-cmd 애플리케이션 모듈이 만든 변경 사항을 프로세스 간 통신 없이 shell 변수로 바로 넘길 수 있습니다
:::

:::li 외부 명령어 모드
`POSIX Shell`을 런타임으로 띄워 x-cmd를 사용합니다.

`비POSIX Shell`은 x-cmd 코드를 직접 실행할 수 없으므로, 시스템 shell이 x-cmd를 외부 명령어로 호출합니다.

**실제 경험:**
- 시스템 shell(/bin/sh)은 시작이 매우 빠릅니다. x-cmd는 엄격한 지연 로딩으로 구성돼 있어 지연이 최소입니다
- x-cmd의 대부분 사용 사례는 TUI 애플리케이션(`x ollama`, `x gh`, `x ls` 등)이라 외부 명령어 모드에서 완전히 동작합니다
- 네트워크 지연에 비해 프로세스 시작 오버헤드는 무시할 만합니다
:::
::::

## POSIX Shell -- 기본은 라이브러리 함수 모드

bash, dash, ash, zsh에서는 x-cmd가 기본적으로 **라이브러리 함수 모드**로 동작합니다.

::::ul
:::li Bash
`Bash`는 가장 흔한 `POSIX Shell`로, Linux와 Unix 계열 환경에서 널리 쓰입니다.

**Bash 4/5**
- 주류 Linux 배포판과 WSL은 기본으로 Bash 4 또는 Bash 5를 제공합니다
- `Git for Windows`는 2023년부터 Bash 5를 기본으로 씁니다
- `cosmo` 생태계의 Bash도 Bash 5입니다

**Bash 3**
- MacOS 기본 `/bin/sh`는 여전히 Bash 3 기반입니다. GPLv3 라이선스 제약 때문에 당분간 업그레이드되기 어렵습니다
- x-cmd는 코드에 그에 맞는 우회책과 대응을 해 두었습니다
:::

:::li Zsh
MacOS와 Kali Linux 모두 `zsh`를 기본 로그인 shell로 제공합니다. 강력한 대화형 기능과 풍부한 확장 기능을 갖췄습니다.

zsh는 bash, ash, dash와 몇 가지 점에서 다르게 동작합니다. x-cmd는 그 차이에 맞춰 강점은 활용하고 약점은 피합니다.
:::

:::li Dash
Debian과 파생 배포판(Ubuntu, Kali, Manjaro 등)은 `dash`를 기본 `/bin/sh`로 씁니다. dash는 매우 가벼운 shell로 실행이 굉장히 빠르지만 일부 고급 기능이 없습니다.
:::

:::li Ash
`BusyBox`와 `Alpine`의 기본 shell로, Docker와 가벼운 Linux 배포판에서 널리 쓰입니다. 최소한의 Linux 시스템에서 선호하는 shell입니다.
:::
::::

## 비POSIX Shell -- 기본은 외부 명령어 모드

x-cmd는 다음 shell들을 **외부 명령어 모드**로 지원하며, 각 shell의 설계 특성에 맞춰 조정을 적용했습니다:

::::ul
:::li [nushell](/ko/start/nushell.md)
데이터 기반 파이프라인 설계로, 뛰어난 데이터 처리 능력을 갖췄습니다. x-cmd의 데이터 흐름 철학과 잘 맞습니다.
:::

:::li [elvish](/ko/start/elvish.md)
`Lisp` 스타일 문법을 쓰는 함수형 shell로, 독특하고 신선한 설계를 가집니다.
:::

:::li [xonsh](/ko/start/xonsh.md)
Python 문법을 결합한 shell로, shell 기능과 Python 코드 직접 실행을 모두 제공합니다.
:::

:::li [fish](/ko/start/fish.md)
디자인 절충이 훌륭해, 기본적으로 풍부한 완성과 효율적인 대화형 경험을 제공합니다.
:::

:::li [tcsh](/ko/start/tcsh.md)
FreeBSD의 기본 로그인 shell로, 단어 단위 데이터 스트림 처리를 특징으로 합니다.
:::

:::li [powershell](/ko/start/powershell.md)
Windows에 기본 설치된 shell로, 객체 파이프라인 전달을 지원합니다. [모듈](/ko/mod/.md)에 대해 더 알아보기
:::
::::

## 자주 묻는 질문

:::details Ksh 지원 상태 {open}
x-cmd는 Ksh(KornShell), 특히 PD Ksh(OpenBSD 기본 shell)에 대해 제한적으로 지원합니다.

- Ksh 93이 `local` 키워드를 지원하지 않아 호환성 문제가 코드베이스에 꽤 영향을 주므로 단기 지원 우선순위는 아닙니다
- KSH AJM 93u는 함수 변수 스코프 문제가 있어 라이브러리 모드 지원은 어려울 수 있지만 외부 명령어 모드 호환은 가능합니다
- OpenBSD는 아직 완전히 테스트되지 않았고 PKG 시스템도 OpenBSD나 FreeBSD로 이식되지 않아 PD Ksh 대응은 현재 우선순위에 있지 않습니다

요구사항이 있으시면 [이슈를 제출하거나 이메일로 보내 주세요](/ko/start/community.md).
:::
