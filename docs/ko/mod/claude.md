---
url: /ko/mod/claude.md
---
# x claude

claude-code는 Anthropic이 개발한 터미널 기반 AI 프로그래밍 에이전트입니다.

Claude Opus 또는 Sonnet 모델을 기반으로 자연어를 통한 의미적 코드베이스 검색, 패치 생성, 명령 실행 및 Git 작업을 지원합니다.

병렬 작업을 위한 하위 에이전트 워크플로를 지원하며 커맨드라인에서 직접 개발자 생산성을 높여줍니다.

프로젝트: https://github.com/anthropics/claude-code


::: tip x-cmd는 claude-code를 서드파티 모델로 실행하는 다양한 방법을 제공합니다:
- 온디맨드: `x claude mm`(MiniMax), `x claude glm`(Zhipu), `x claude or`(OpenRouter) 같은 명령으로 해당 모듈에서 API 키를 가져와 claude-code를 바로 실행
- 전역 설정: `x claude use glm` 으로 설정을 ~/.claude/settings.json 에 기록하면, 이후 `claude` 를 직접 실행할 때 해당 모델이 사용됩니다
- 프로젝트 설정: `x claude use --project glm` 으로 설정을 현재 프로젝트의 .claude/settings.local.json 에 기록하며, 해당 프로젝트에만 영향을 줍니다
:::


## 예시

Claude Code 사용

```sh
x claude
```

FZF 앱을 실행하여 로컬 세션을 대화형으로 탐색하고 관리

```sh
x claude sess
```

커밋에서 Claude Code의 자동 Co-Author 서명 제거

```sh
x claude attribution rm
```

el 테마로 Claude Code 상태 표시줄 설정 (기본값)

```sh
x claude stl setup
```

최근 7일간의 토큰 사용량과 비용 표시

```sh
x claude usage
```

claude-code를 실행하고 DeepSeek V4 모델에 연결합니다.

```sh
x claude ds
```

claude-code가 MiniMax Coding Plan을 사용하도록 설정

```sh
x claude use minimax
```

claude-code가 Xiaomi Token Plan을 사용하도록 설정

```sh
x claude use other "https://token-plan-cn.xiaomimimo.com/anthropic" MIMO_API_KEY mimo-v2.5-pro
```

## 사용법

```sh
x claude [FLAGS] [SUB_COMMAND]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--yolo` | 모든 작업을 자동으로 승인 (--dangerously-skip-permissions의 별칭) |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x claude use](/ko/mod/claude/use.md) | claude-code가 지정된 서드파티 모델 제공자를 사용하도록 설정 |
| [x claude unuse](/ko/mod/claude/unuse.md) | claude-code에서 서드파티 모델 제공자 설정을 제거하고 Anthropic 기본 API로 되돌립니다 |
| [x claude openrouter](/ko/mod/claude/openrouter.md) | claude-code를 실행하고 OpenRouter를 통해 AI 모델에 접속 |
| [x claude deepseek](/ko/mod/claude/deepseek.md) | claude-code를 실행하고 DeepSeek 모델에 연결합니다. |
| [x claude kimi](/ko/mod/claude/kimi.md) | claude-code를 실행하고 kimi 코드 모델에 연결합니다. |
| [x claude moonshot](/ko/mod/claude/moonshot.md) | claude-code를 시작하고 Moonshot AI 모델에 연결합니다. |
| [x claude zhipu](/ko/mod/claude/zhipu.md) | claude-code를 실행하고 zhipu 모델에 연결합니다. |
| [x claude siliconflow](/ko/mod/claude/siliconflow.md) | claude-code를 실행하고 SiliconCloud API 모델에 연결합니다. |
| [x claude doubao](/ko/mod/claude/doubao.md) | claude-code를 시작하고 doubao 모델에 연결합니다. |
| [x claude ali](/ko/mod/claude/ali.md) | claude-code를 실행하고 Aliyun Bailian 모델에 연결합니다. |
| [x claude baidu](/ko/mod/claude/baidu.md) | claude-code를 실행하고 Baidu Qianfan 모델에 연결합니다. |
| [x claude tencent](/ko/mod/claude/tencent.md) | claude-code를 시작하고 Tencent Cloud 모델에 연결합니다. |
| [x claude mthreads](/ko/mod/claude/mthreads.md) | claude-code를 실행하고 MOORE THREADS 모델에 연결합니다. |
| [x claude minimax](/ko/mod/claude/minimax.md) | claude-code를 실행하고 MiniMax 모델에 연결합니다. |
| [x claude skill](/ko/mod/claude/skill.md) | Claude Skill 관리 |
| [x claude statusline](/ko/mod/claude/statusline.md) | Claude Code의 상태 줄 구성 요소를 관리합니다 (`x theme statusline`과 동일) |
| [x claude usage](/ko/mod/claude/usage.md) | 토큰 사용량과 비용 분석 |
| [x claude session](/ko/mod/claude/session.md) | 로컬 Claude Code 세션 관리 |
| [x claude create](/ko/mod/claude/create.md) | Claude Code용 플러그인, Skill, 훅 등 생성을 초기화 |
| [x claude setting](/ko/mod/claude/setting.md) | Claude Code 로컬 설정 구성 파일 관리 |
| [x claude attribution](/ko/mod/claude/attribution.md) | AI 생성 콘텐츠 저작자 표시 설정 관리 |
