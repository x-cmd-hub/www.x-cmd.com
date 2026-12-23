---
url: /ko/mod/agent.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span>

x-cmd을 Claude, Codex, Cursor, Kimi 등 AI 도구에 통합합니다.



두 가지 작동 모드:
1. request - 간단한 질의응답에 적합한 단발성 빠른 호출
2. job - 자동 계획 및 실행으로 완료까지 수행하는 장기 반복 작업


::: tip
처음 사용할 때는 먼저 `x agent setup`을 실행해 초기화한 다음 `x agent --cfg zero_harness=claude`를 실행해 기본 AI 도구를 설정하세요
:::

::: tip 빠른 시작:
1. `x agent request "Explain this code"` —— 단발성 질의응답
2. `x agent run "Add unit tests"` —— 자동 반복으로 작업 완료
3. `x agent run ./agent.md "Fix the bug"` —— 미리 정의한 설정으로 실행
:::

::: tip Harness는 AI 도구의 호출 인터페이스입니다. 일반적인 옵션:
- claude —— Claude Code(가장 기능이 풍부함, 권장)
- codex —— OpenAI Codex
- codex-ds —— OpenAI Codex + DeepSeek 모델
- kimi-cli —— Kimi CLI
- gemini-cli —— Google Gemini
- opencode —— 오픈소스 멀티모델 도구

전체 목록은 `x agent --cfg` 힌트 참조
:::

::: tip job 작업 데이터는 기본적으로 `~/.x-cmd/data/agent/job/`에 저장되며 작업마다 하나의 디렉터리(타임스탬프 이름)가 생성됩니다
`--job-id`를 사용하면 여러 명령에서 같은 작업을 참조할 수 있습니다. 예:



`x agent run --job-id mytask ./agent.md "do it"` 실행 후 `x agent job status --job-id mytask`
:::

::: tip `tdown`은 `teardown`의 준말로, 설정 해체 / 제거를 의미합니다.
`setup`이 한 작업을 되돌립니다. 즉, `setup`이 설치한 x-cmd 프롬프트와 skill0 심볼릭 링크를 제거합니다.
:::

::: tip claude-code는 2.1.41+ 버전부터 `claude auth` 하위 명령을 지원합니다
업그레이드: `x env use claude-code` 또는 `npm install -g @anthropic-ai/claude-code`
:::


## 예시

예제: 초기화하고 기본 AI 도구 선택

```sh
x agent init
```

예제: AI 도구 첫 설정

```sh
x agent setup
```

예제: Claude를 기본 도구로 설정

```sh
x agent --cfg zero_harness=claude
```

예제: 단발성 AI 질의응답

```sh
x agent request "Explain this code"
```

예제: 장기 작업 생성 및 실행

```sh
x agent run "Add unit tests"
```

예제: 설정으로 표준화 작업 실행

```sh
x agent run ./agent.md "Fix the bug"
```

예제: workspace에서 대화형 AI 채팅 시작

```sh
x agent chat --workspace ./myproject
```

예제: 작업 상태 확인(YAML 형식)

```sh
x agent job status --job-id mytask --yml
```

예제: Claude Code 세션 로그를 분석하여 턴을 기준으로 비용 및 효율 통계 추출

```sh
x agent stat parse claude --session-id <uuid>
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x agent init](/ko/mod/agent/init.md) | agent 구성을 초기화하고 대화형으로 기본 AI 도구를 선택해 설정합니다 |
| [x agent setup](/ko/mod/agent/setup.md) | 원클릭으로 모든 주요 AI 도구를 설정하고 x-cmd 프롬프트와 스킬을 자동 설치합니다 |
| [x agent tdown](/ko/mod/agent/tdown.md) | setup 설정 해체(teardown), x-cmd 프롬프트와 skill0 심볼릭 링크 제거 |
| [x agent unify](/ko/mod/agent/unify.md) | 흩어진 AI 도구 설정을 통합된 ~/AGENTS.md로 병합합니다 |
| [x agent request](/ko/mod/agent/request.md) | 단발성 비대화형 AI 간단 작업 — 프롬프트 전송 후 명령을 자동 실행하고 파일을 수정한 뒤 종료합니다 |
| [x agent chat](/ko/mod/agent/chat.md) | 세션 재사용과 workspace 바인딩을 지원하는 대화형 AI 대화를 시작합니다 |
| [x agent --cfg](/ko/mod/agent/--cfg.md) | 영구 설정(파일에 기록되며 shell 세션 간에 유효) |
| [x agent --cur](/ko/mod/agent/--cur.md) | 임시 설정(현재 shell 세션에서만 유효하며 파일에 기록되지 않음) |
| [x agent run](/ko/mod/agent/run.md) | [바로 가기 별칭] `x agent job run`과 동일하며, 미리 정의한 agent 설정으로 작업을 실행합니다 |
| [x agent isready](/ko/mod/agent/isready.md) | agent 초기화가 완료되었는지 확인합니다 |
| [x agent job](/ko/mod/agent/job.md) | 장기 반복 작업 관리(생성, 실행, 모니터링, 중지) |
| [x agent stat](/ko/mod/agent/stat.md) | [실험적] AI agent 세션 로그에서 턴을 기준으로 비용 및 효율 통계를 추출합니다 |
| [x agent classify](/ko/mod/agent/classify.md) | LLM으로 콘텐츠를 미리 정의된 카테고리로 분류합니다(--category로 후보 정의, 위치 인수 `-`는 stdin 읽기) |
