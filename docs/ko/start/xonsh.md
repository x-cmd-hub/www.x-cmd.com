---
url: /ko/start/xonsh.md
---

<h1 class="visually-hidden">Xonsh</h1>

## 개요

xonsh는 Python 기반 셸로, 명령줄에서 Python 명령어와 셸 명령어를 섞어 쓸 수 있습니다. x-cmd 도구 모음은 xonsh와 연동해 기능과 사용 경험을 더 넓힙니다.

## x-cmd 설치

::::ol
:::li curl 사용
```sh
curl https://get.x-cmd.com | sh
xonsh
```
:::

:::li wget 사용
```sh
wget -O- https://get.x-cmd.com | sh
xonsh
```
:::

:::li 기존 x-cmd 설치 활성화
x-cmd가 이미 설치되어 있는데 xonsh에서 명령어를 찾지 못한다면:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x onsh --setup'
xonsh
```
:::
::::

## `x onsh --setup`이 .xonshrc에 하는 변경

`x onsh --setup`을 실행하면 xonsh가 시작될 때 [x-cmd xonshrc](https://github.com/x-cmd/x-cmd/blob/main/mod/onsh/lib/rc/xonshrc) 모듈이 쓰이도록 `$HOME/.xonshrc`에 시작 줄이 추가됩니다.

### 활성화 코드

```
test -e "$HOME/.x-cmd.root/local/data/xonsh/xonshrc" && source "$HOME/.x-cmd.root/local/data/xonsh/xonshrc" # boot up x-cmd.
```

- 식별용 주석 `# boot up x-cmd.`로 끝납니다
- 목적: 강화된 함수를 불러오고 PATH 항목을 추가합니다
- 방침: 사용자 설정을 잃지 않도록 .xonshrc에서 삭제하는 코드를 최대한 줄입니다

:::tip 설정 팁
x-cmd로 설치한 도구(starship, asdf 등) 중 .xonshrc에서의 활성화나 설정이 필요한 도구가 있다면, 설정 코드를 x-cmd 활성화 코드의 **뒤에** 두세요.
:::

## FAQ

:::details 지원 상태 {open}
**지원 시스템/환경:** Linux, MacOS, WSL, Cygwin, MSYS2 (Gitbash 등)

**x-cmd가 제공하는 도구:**
- [자주 쓰는 명령어 래퍼](/ko/mod/zuz.md): cd, ip, ps, tar, apt, brew 등. 기본 명령어보다 똑똑하게 동작합니다
- [가벼운 패키지 관리](/ko/pkg/.md): shell과 awk로 구현되어 있어 자주 쓰는 소프트웨어를 빠르게 받아올 수 있습니다
- [편리한 웹사이트 CLI](/ko/mod/cht.md): github.com, cht.sh 등의 API 래퍼
- [AI 도구](/ko/mod/openai.md): ChatGPT/Gemini/Jina.ai 등을 위한 CLI

**참고**: 위 지원 기능은 현재 Beta 단계입니다.
:::

:::details 현재 문제점 {open}
1. **@ 명령어 호출 문제**

   xonsh에서 `@<name>`은 어노테이션으로 해석됩니다. 인자가 없을 때(예: `@gemini`) xonsh는 데코레이트된 함수를 넘길 때까지 기다립니다. `;`를 입력하면 이를 피할 수 있습니다. 예: `@gemini ;`.

2. **파이프 문제**

   xonsh 환경 변수를 참조하려고 x 명령어를 함수로 감싸면 파이프를 다루고 감지하는 것이 까다로워집니다. 그래서 현재 x 명령어는 환경 변수를 끄고 파일을 거쳐 넘기는 방식을 씁니다. 그래야 파이프가 제대로 동작합니다.
:::
