---
url: /ko/start/mod.md
---

# X-CMD의 모듈

X-CMD의 각 기능은 shell/awk 코드로 된 <u>모듈</u>로 패키징됩니다:

- 코어 모듈을 제외하면 모듈은 **필요할 때(on-demand)** 로드됩니다
- 가볍게 동작하도록 주로 POSIX Shell로 구현했습니다
- 성능이 중요한 기능은 오픈소스 바이너리를 감싼 shell wrapper를 씁니다

`x <module-name>`으로 모듈을 바로 호출할 수 있습니다. 자주 쓰는 모듈은 직접 호출하는 함수도 제공합니다.

::::ul
:::li 압축과 해제: zuz 모듈
- `x z`는 `x zuz z`를 호출해 확장자에 따라 파일을 압축합니다
- `x uz`는 어떤 형식의 아카이브든 풀어냅니다
- [=> zuz 문서](/ko/mod/zuz.md)
:::

:::li 강화된 cd: cd 모듈
- autojump, z와 비슷하게 강화된 cd
- `cd`가 `x cd`를 호출해 유연하게 디렉터리를 오갑니다
- alias 설정: `alias c='x cd'`
- [=> cd 문서](/ko/mod/cd.md)
:::

:::li 테마 전환: theme 모듈
`x theme`으로 테마를 선택합니다. bash/zsh/dash/ash를 지원합니다
- [theme 모듈 문서](/ko/mod/theme.md)
- [theme 빠른 시작](/ko/theme/.md)
:::

:::li 환경 관리: env 모듈
nvm + pyenv + sdkman + direnv를 합친 것입니다. 기능은 asdf와 비슷하지만 내부 구현이 다릅니다
- [env 모듈 문서](/ko/mod/env.md)
:::

:::li 워크스페이스 관리: ws 모듈
사용자 정의 환경 변수와 전용 스크립트 모듈을 갖춘 <sup>워크스페이스</sup> 환경 관리를 제공합니다
- [ws 모듈 문서](/ko/mod/ws.md)
:::
::::

## 코어 모듈: env와 pkg

X-CMD는 멀티 버전 툴체인의 다운로드, 사용, 관리를 제공합니다:

- **env**: 환경 관리 기능 구현
- **pkg**: 사용하기 편한 wrapper 모듈

X-CMD는 종합적인 패키지 매니저가 아닙니다. 핵심 목표는:

1. 빠른 스크립트 배포를 위한 개발 런타임 제공 (sudo 불필요, 수동 설치 불필요)
2. sudo 권한 없이 자주 쓰는 도구 제공
3. 도구가 크로스 플랫폼이라 어디서든 스크립트를 쉽게 짜고 쓸 수 있음

- [env](/ko/mod/env.md) 모듈 문서
- [pkg 목록](/ko/pkg/.md)

## 소프트웨어 사용 패턴

::::ol
:::li 임시 사용
`x <software-name>`은 필요할 때마다 받아서 실행합니다. **설치하지 않는 모드**
- `x <software-name>`으로만 호출할 수 있습니다
- 빠르고 사용자 환경을 어지럽히지 않습니다
:::

:::li 현재 환경에 설치
`x env try jq`는 jq를 현재 환경에 설치합니다
- `jq`로 바로 호출할 수 있습니다
- 다른 shell에는 영향 없이 현재 shell의 환경 변수만 바꿉니다
:::

:::li 전역 설치
전역 설치는 `x env use jq`
- 바이너리가 x-cmd의 bin 디렉터리에 추가됩니다
- 자동으로 `$PATH`에 추가되어 모든 shell에서 쓸 수 있습니다
:::
::::

::: warning 환경 변수 예외
일부 소프트웨어는 설치 후 추가 환경 변수가 필요합니다. 예: 오래된 Java 버전은 `JAVA_HOME`이 필요합니다.

- 환경 변수는 현재 shell과 새로 시작한 shell에서만 로드됩니다
- 다른 shell은 재시작하거나 `x env boot java`를 사용해야 합니다
:::

## 더 많은 모듈

[=> 모듈 목록](/ko/mod/.md)에는 자주 쓰이는 안정 모듈이 담겨 있습니다. 목록에 없는 모듈도 쓸 수 있지만 문서는 아직 준비 중이고 기능이 바뀔 수 있습니다.

## 자주 묻는 질문

:::details 개발 중인 모듈은 언제 공개되나요? {open}

현재 약 200개의 모듈을 개발하고 있습니다. 자원이 한정돼 있어 필수 모듈만 공개하고 있습니다.
:::

:::details x-cmd의 작업을 어떻게 후원할 수 있나요? {open}

- [x-cmd hub](https://hub.x-cmd.com) / [hub 빠른 시작](/ko/start/hub.md)
- [x-cmd 후원 프로그램](/ko/support.md)
:::
