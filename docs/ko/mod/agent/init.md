---
url: /ko/mod/agent/init.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> init

agent 구성을 초기화하고 대화형으로 기본 AI 도구를 선택해 설정합니다


::: tip `x agent init`는 무엇을 하나요?
기본 AI 도구(예: Claude Code, Codex, Kimi CLI)를 선택하고 설정합니다.

보통 한 번만 실행하면 됩니다. 나중에 `x agent --cfg`로 기본값을 확인하거나 변경하세요.

참고: init은 setup이 아닙니다.
- init: 기본 AI 도구를 선택하고 로그인 / API 키를 확인합니다.
- setup: x-cmd 프롬프트와 스킬을 AI 도구 디렉터리에 설치합니다.

권장: 먼저 `x agent init`을 실행한 다음 `x agent setup`을 실행하세요.

기본값을 변경하지 않고 도구를 일시적으로 전환하려면 `x agent --cur set zero_harness=<tool-name>`을 사용하세요.
:::

::: tip 지원되는 AI 도구:
- claude / claude-* — Claude Code 및 공급자별 변형
- codex — OpenAI Codex
- codex-ds — OpenAI Codex + DeepSeek 모델
- cursor — Cursor Agent
- gemini-cli — Google Gemini
- opencode — 오픈 소스 멀티모델 도구
- kimi-cli — Kimi CLI
:::


## 예시

예제: 설정 초기화 및 기본 AI 도구 대화형 선택(최소 모드)

```sh
x agent init
```

예제: 전체 구성 모드, 지원되는 모든 AI 도구 표시

```sh
x agent init --full
```

## 사용법

```sh
x agent init
```