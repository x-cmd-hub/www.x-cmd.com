---
url: /ko/start/elvish.md
---

<h1 class="visually-hidden">Elvish</h1>

## 개요

Elvish는 Go로 작성된 현대적인 shell로, 명령줄에서 복잡한 데이터 처리와 대화형 작업을 원하는 사용자에게 알맞습니다. x-cmd 툴킷은 Elvish와 통합해 기능과 사용자 경험을 개선합니다.

## x-cmd 설치하기

::::ol
:::li curl 사용하기
```sh
curl https://get.x-cmd.com | sh
elvish
```
:::

:::li wget 사용하기
```sh
wget -O- https://get.x-cmd.com | sh
elvish
```
:::

:::li 기존 x-cmd 설치본 활성화하기
x-cmd가 이미 설치돼 있는데 Elvish에서 명령어를 찾을 수 없다면:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x elv --setup'
elvish
```
:::
::::

:::info 설치 중 나타날 수 있는 오류
설치 과정에서 아래 오류가 보일 수 있습니다:

```sh
sh: Cannot set tty process group (No such process)
```

파이프로 명령어를 넘기면서 `sh -i`를 쓸 때 발생합니다. `sh -i`는 상호작용을 위한 제어 터미널(tty)을 얻을 수 없기 때문입니다. shell의 정상적인 동작이며 x-cmd 설치나 동작에는 영향을 주지 않습니다. 무시해도 됩니다.
:::

## `x elv --setup`이 rc.elv에 가하는 변경

`x elv --setup`을 실행하면 다음 작업이 수행됩니다:

1. 두 모듈 [x.elv](https://github.com/x-cmd/x-cmd/blob/main/mod/elv/lib/rc/x.elv)와 [a.elv](https://github.com/x-cmd/x-cmd/blob/main/mod/elv/lib/rc/a.elv)를 `$HOME/.config/elvish/lib`에 추가합니다
2. `$HOME/.config/elvish/rc.elv`에 이 모듈들을 시작 시 활성화하는 줄을 추가합니다

### 활성화 코드

```sh
use os; if (os:is-regular $E:HOME/.config/elvish/lib/x.elv) { use x; x:init; }     # boot up x-cmd in Elvish.
```

- 코드 삽입은 [elv 모듈 코드](https://github.com/x-cmd/x-cmd/blob/4564500d90cb213e5c914d1bf05aef48159ce29d/mod/elv/lib/__setup#L57)가 수행합니다
- 끝에 식별용 주석 `# boot up x-cmd in Elvish.`가 붙습니다
- 목적: 강화된 함수를 불러오고 PATH 항목 추가
- 전략: 사용자의 설정을 실수로 지우지 않도록 rc.elv에서 삭제되는 코드를 최소화합니다

:::tip 설정 팁
x-cmd로 설치한 도구(starship, asdf 등) 중 `rc.elv`에서 설정이 필요한 것이 있다면, 설정 코드를 x-cmd 활성화 코드의 **뒤에** 두세요.
:::

## 자주 묻는 질문

:::details 지원 상태 {open}
1. **pixi 설치와 자동 활성화 지원**

2. **@로 시작하는 alias 지원**
   - @로 시작하는 alias는 주로 LLM 모듈(chat 모듈의 @gpt, @gemini, writer 모듈의 @zh, @en 등)에 쓰입니다
   - Elvish는 @로 시작하는 alias를 지원하지 않기 때문에 writer 모듈 alias는 `a:en`, `a:zh`로 제공합니다
   - `a:` 방식은 이미 모듈 wrapper에 쓰이고 있어 writer는 모든 언어 alias를 바로 활성화합니다(다른 shell은 시스템 언어에 따라 켭니다)
   - 현재 Elvish에서는 `x boot alias disable [chat|writer]`로 시작 시 alias를 끌 수 없습니다

**참고**: 위 지원 기능은 현재 Beta 단계입니다.
:::
