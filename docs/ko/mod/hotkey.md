---
url: /ko/mod/hotkey.md
---
# x hotkey

Bash/Zsh에서 유용한 위젯에 키보드 단축키를 바인딩



  co (Ctrl+X):          "command not found" 오류를 AI에게 보내 도움을 요청

  fzf-history (Ctrl+R): FZF로 명령 기록 퍼지 검색

  fzf-file (Ctrl+T):    FZF로 대화형 파일 검색

  fzf-cd (Alt+C):       FZF로 디렉터리 빠르게 이동


::: tip
Bash 및 Zsh 환경만 지원
:::


## 예시

co 위젯을 임시로 사용해 본다. Ctrl+X 를 눌러 AI 도움말을 받는다

```sh
x hotkey try co
```

단축키를 영구적으로 활성화. Ctrl+R 기록, Ctrl+T 파일, Alt+C 디렉터리

```sh
x hotkey use fzf-history fzf-file fzf-cd
```

시작 목록에서 fzf-cd 제거. 지금은 사용할 수 있지만 셸을 다시 열면 Alt+C 는 동작하지 않음

```sh
x hotkey unuse fzf-cd
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x hotkey try](/ko/mod/hotkey/try.md) | 단축키를 임시로 사용해 본다. 셸을 다시 열면 사라진다 |
| [x hotkey use](/ko/mod/hotkey/use.md) | 단축키를 영구적으로 활성화 |
| [x hotkey unuse](/ko/mod/hotkey/unuse.md) | 시작 목록에서 단축키 제거 (현재 세션에서는 여전히 동작, 셸을 다시 열면 동작하지 않음) |
| [x hotkey co](/ko/mod/hotkey/co.md) | AI 어시스턴트 위젯 설정 |
