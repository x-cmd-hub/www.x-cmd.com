---
url: /ko/mod/tmux.md
---
# x tmux

흔한 작업을 단순하게 하는 tmux 래퍼입니다. 터미널에서 세션, 윈도우, 페인의 생성, 관리, 전환을 더 편리한 명령과 합리적인 기본 동작으로 제공합니다.


::: info 'tmux' 옵션을 확장합니다.
자세한 내용은 `tmux --help` 를 참고하세요.
:::

::: tip
인수 없이 `:session` 만 주면 quickenter 를 거칩니다 — 자동 생성하지 않고, 이미 있으면 바로 붙습니다.
:::


## 사용법

```sh
x tmux [FLAGS] [SUB_COMMAND]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--setup` | x-cmd tmux 설정을 초기화합니다 (최초 사용 시 한 번 실행) |
| `--clear` | ~/.tmux.conf 에서 x-cmd 부트스트랩 줄을 제거합니다 |
| `--man` | tmux 매뉴얼 보기 |
| `--runmain` | 나머지 인자를 시스템 tmux 로 그대로 전달합니다 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x tmux :](/ko/mod/tmux/:.md) | tmux 세션으로 빠르게 들어가기 (예: `:<session>`) |
| [x tmux load](/ko/mod/tmux/load.md) | JSON/YAML 설정 파일에서 tmux 레이아웃 불러오기 (기본값: ws.{yml,json} / tmux.{yml,json}) |
| [x tmux theme](/ko/mod/tmux/theme.md) | tmux 테마 관리 (ls / use / unuse / current / --app) |
| [x tmux msg](/ko/mod/tmux/msg.md) | 네이티브 tmux 의 'display-message' 약자 |
| [x tmux pop](/ko/mod/tmux/pop.md) | 네이티브 tmux 의 'display-popup' 약자 |
| [x tmux src](/ko/mod/tmux/src.md) | 네이티브 tmux 의 'source-file' 약자 |
| [x tmux prompt](/ko/mod/tmux/prompt.md) | 네이티브 tmux 의 'command-prompt' 약자 |
| [x tmux confirm](/ko/mod/tmux/confirm.md) | 네이티브 tmux 의 'confirm-before' 약자 |
