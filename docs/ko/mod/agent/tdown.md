---
url: /ko/mod/agent/tdown.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> tdown

setup 설정 해체(teardown), x-cmd 프롬프트와 skill0 심볼릭 링크 제거


::: info tdown은 teardown의 줄임말로, setup이 수행한 설정을 되돌립니다:
1. ~/.agents/AGENTS.md, ~/CLAUDE.md, ~/.codex/AGENTS.md, ~/.gemini/GEMINI.md, ~/.config/opencode/AGENTS.md에서 x-cmd 프롬프트 제거
2. ~/.agents, ~/.claude, ~/.codex, ~/.config/opencode, ~/.openclaw 아래의 skills/skill0 심볼릭 링크 제거
3. 빈 skills 디렉터리 제거

빈 markdown 파일은 유지됩니다. unify가 생성한 ~/AGENTS.md와 심볼릭 링크는 영향을 받지 않습니다.
:::


## 예시

예제: x-cmd agent 설정 제거(teardown)

```sh
x agent tdown
```

## 사용법

```sh
x agent tdown
```