---
url: /ko/start/tcsh.md
---

<h1 class="visually-hidden">tcsh</h1>

## 개요

tcsh는 명령줄 자동 완성, 명령줄 편집 같은 기능을 갖춘 프로그래밍 가능한 C 셸입니다. x-cmd 툴킷은 tcsh와 통합해 기능과 사용자 경험을 개선합니다.

## x-cmd 설치하기

::::ol
:::li curl 사용하기
curl을 사용해 tcsh에 x-cmd를 다운로드하고 설치합니다:

```sh
curl https://get.x-cmd.com | sh
tcsh
```
:::

:::li wget 사용하기
wget을 사용해 tcsh에 x-cmd를 다운로드하고 설치합니다:

```sh
wget -O- https://get.x-cmd.com | sh
tcsh
```
:::

:::li 기존 x-cmd 설치본 활성화하기
x-cmd가 이미 설치돼 있는데 tcsh에서 명령어를 찾을 수 없다면, 다음 명령어로 활성화합니다:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x tcsh --setup'
tcsh
```
:::
::::

## 자주 묻는 질문

:::details 지원 상태 {open}
**지원 시스템/환경:** Linux, MacOS, WSL, Cygwin, MSYS2 (Gitbash 등)

**x-cmd가 제공하는 도구:**
- [자주 쓰는 명령어 wrapper](/ko/mod/zuz.md): cd, ip, ps, tar, apt, brew 등, 네이티브 명령어보다 더 똑똑합니다
- [가벼운 패키지 관리](/ko/pkg/.md): shell과 awk로 구현되어 자주 쓰는 소프트웨어를 빠르게 설치합니다
- [실용적인 웹사이트 CLI](/ko/mod/cht.md): github.com, cht.sh 등의 API wrapper
- [AI 도구](/ko/mod/openai.md): ChatGPT/Gemini/Jina.ai 등의 CLI

**참고**: 위 지원 기능은 현재 Beta 단계입니다.
:::
