---
url: /ko/mod/claw/cookbook-2.md
---

# AI 에이전트를 Feishu 에 연결하기

AI 를 Feishu 와 연동할 때 많은 개발자가 공통적으로 만나는 문제가 있습니다. 기존 해법(예: openclaw)은 메시지를 처리하기 위해 내장된 Agent 엔진에 묶어 두는 것을 요구하는 경우가 많습니다. 그런데 작업 흐름이 Claude Code, Cursor, Codex 같은 로컬 엔진에 크게 의존한다면, 이런 강제 바인딩은 제약이 됩니다.

**`x-cmd`** 가 제공하는 `x claw` + `x feishu` 도구 체인은 이 문제를 해결합니다. Feishu 메시지를 어떻게 받을지, 어떤 AI 엔진(Claude / Codex / Kimi / Gemini)이 처리할지를 **전부 직접 결정할 수 있습니다.**

## Feishu 1:1 대화에 연결하기

아래 단계를 따라 AI 에이전트를 Feishu 1:1 대화와 연동하면, 에이전트가 개인 AI 비서가 됩니다 — Feishu 에서 직접 대화하며 언제든 도움을 받을 수 있습니다.

### 1단계: Feishu 로그인하고 봇 설정하기

다음 명령을 실행하고 QR 코드를 스캔해 Feishu 에 로그인합니다:

```bash
x feishu login
```

<img src="/image/mod/claw.2_1.webp" alt="feishu login" style="max-width: 400px; width: 100%;" />

Feishu 앱으로 QR 코드를 스캔하면 아래 중 하나를 고르라는 안내가 나옵니다:

- **기존 봇 선택**: 이전에 Feishu 봇을 만든 적이 있으면 목록에서 바로 고르면 됩니다
- **새 봇 만들기**: 처음 쓸 때는 이 항목을 고르세요. 시스템이 Feishu 봇을 자동으로 만들어 줍니다

로그인이 성공하면 봇 자격 증명(app_id 와 app_secret)이 자동으로 저장되고, 봇이 1:1 대화 id(1:1 대화 모니터링 서비스를 시작하는 데 필요)를 확보하려고 메시지를 보냅니다.

### 2단계: AI 에이전트 설정하기

인터랙티브 설정 명령을 실행해 사용할 에이전트 도구를 고릅니다:

```bash
x agent init
```

- **기존 설정**: 이전에 Claude Code 나 Codex 를 설정한 적이 있으면 목록에서 바로 고르면 됩니다
- **처음 설정**: 처음 쓸 때는 "Claude Code + Minimax" 를 예로, x-cmd 가 띄운 TUI 화면에서 `claude-minimax` 를 선택하고 API Key 를 입력한 뒤 Enter 를 누르면 설정이 빠르게 끝납니다

### 3단계: Feishu 에 연결하기

위 설정을 마친 뒤 다음 명령으로 `claw` 서비스를 시작하면 Feishu 메시지와 선택한 AI 에이전트를 이어 줍니다:

```bash
x claw start --feishu
```

연결에 성공하면 Feishu 1:1 대화 창에서 바로 대화할 수 있어 일상 업무를 위한 개인 비서가 됩니다.

## 자주 묻는 질문

### Q: AI 가 가끔 답변이 느린 이유는 무엇인가요?

x feishu 가 **적응형 폴링(Adaptive Polling)** 방식을 쓰기 때문입니다. Feishu API 의 속도 제한에 걸리지 않고 자원 사용을 최적화하려고, x feishu 는 각 그룹의 최근 활동량에 따라 메시지 폴링 간격을 동적으로 조정합니다:

| 그룹 활동 | 마지막 메시지 이후 경과 시간 | 폴링 간격 |
| --- | --- | --- |
| 활성 | 1분 이내 | 2초 |
| 보통 | 5분 이내 | 10초 |
| 비활성 | 5분 초과 | 30초 |
