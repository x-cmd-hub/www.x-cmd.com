---
url: /ko/start/nushell.md
---

<h1 class="visually-hidden">Nushell</h1>

## 개요

Nushell은 Rust로 만들어진 shell로, 현대적인 사용자 인터페이스와 강력한 데이터 처리 능력을 제공합니다. x-cmd 툴킷은 Nushell과 통합해 기능과 사용자 경험을 개선합니다.

## x-cmd 설치하기

::::ol
:::li 한 줄 설치
curl 또는 wget로 Nushell에 x-cmd를 다운로드하고 설치합니다:

```bash
curl https://get.x-cmd.com | sh
```

또는

```bash
wget -O- https://get.x-cmd.com | sh
```
:::

:::li 기존 x-cmd 설치본 활성화하기
x-cmd가 이미 설치돼 있는데 Nushell에서 명령어를 찾을 수 없다면:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x nu --setup'
nu
```
:::
::::

## 테마 커스터마이징

x-cmd의 [theme 모듈](/ko/mod/theme.md)은 POSIX shell만 지원하지만, x-cmd를 통해 ohmyposh와 starship 테마를 쉽게 쓸 수 있습니다:

```bash
x starship
```

```bash
x ohmyposh
```

x-cmd는 전용 [starship](/ko/mod/starship.md), [ohmyposh](/ko/mod/ohmyposh.md) 모듈을 제공하며 자동 설치, 설정, 테마 미리보기 기능을 지원합니다. 통합된 테마 제어 명령어로 원하는 테마를 쉽게 설정할 수 있습니다.

## `x nu --setup`이 하는 일

`x nu --setup`을 실행하면 `$HOME/.config/nushell/env.nu`에 시작용 줄이 추가됩니다:

```
const ___X_CMD_ROOT = '$HOME/.x-cmd.root'; source $"($___X_CMD_ROOT)/local/data/nu/rc.nu"; # boot up x-cmd
```

이 줄은:
- 강화된 함수를 불러옵니다
- PATH 항목을 추가합니다
- 끝에 식별용 주석 `# boot up x-cmd.`를 붙입니다

:::tip 설정 팁
x-cmd로 설치한 도구(starship, asdf 등) 중 env.nu에서 활성화나 설정이 필요한 것이 있다면, 설정 코드를 x-cmd 활성화 코드의 **뒤에** 두세요.
:::

## 자주 묻는 질문

:::details 지원 상태 {open}
1. **pixi 설치와 자동 활성화 지원**

2. **@로 시작하는 alias 지원**
   - @로 시작하는 alias는 주로 LLM 모듈(chat 모듈의 @gpt, @gemini, @o, writer 모듈의 @zh, @en 등)에 쓰입니다
   - Nushell은 @로 시작하는 alias를 지원하지 않기 때문에 writer 모듈 alias는 `a:en`, `a:zh`로 제공합니다
   - 현재 Nushell에서는 `x boot alias disable [c|xx|xw|xd|xg|xp|co|coco|chat|writer]`로 시작 시 alias를 끌 수 없습니다

**참고**: 위 지원 기능은 현재 Beta 단계입니다.
:::

:::details 현재 이슈 {open}
**파이프 이슈**: x 명령어를 함수로 감싸서 Nushell 환경 변수에 접근하려고 하면 파이프 처리와 감지가 어려워집니다. 그래서 현재 x 명령어는 환경 변수를 끄고 파일 기반으로 넘겨서 파이프가 정상 동작하도록 했습니다.
:::
