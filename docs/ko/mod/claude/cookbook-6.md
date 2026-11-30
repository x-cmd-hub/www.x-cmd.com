---
url: /ko/mod/claude/cookbook-6.md
---

# Claude Code OpenRouter 멀티 모델 게이트웨이 튜토리얼 - x claude openrouter 설정 가이드

[OpenRouter](https://openrouter.ai) 는 Anthropic, OpenAI, Google, Meta, DeepSeek 같은 여러 업체의 수백 개 모델을 하나의 OpenAI 호환 인터페이스 뒤에 모아 놓은 통합 LLM API 게이트웨이입니다. 이 튜토리얼은 `x claude openrouter` 을 통한 전체 연동 과정을 안내합니다.

## 🚀 빠른 시작

전체 과정은 세 단계면 끝납니다: Key 받기 → 설정 초기화 → Claude Code 실행.

::::ol
:::li OpenRouter API Key 받기
[openrouter.ai/keys](https://openrouter.ai/keys) 로 접속해 가입하고 새 API Key 를 만드세요. 나중에 용도별로 사용량과 할당량을 관리할 수 있도록 Claude Code 전용 Key 를 따로 만드는 것을 권합니다.
:::

:::li OpenRouter 설정하기
명령 하나를 실행해 인터랙티브 설정으로 들어갑니다:
```bash
x openrouter init
```
시스템이 방금 발급받은 API Key 를 붙여 넣으라고 안내하고, 기본 주 모델과 서브에이전트 모델도 함께 지정할 수 있습니다. 설정이 끝나면 x-cmd 가 Key 와 엔드포인트, 기본 모델을 환경 변수에 안전하게 기록해 `x claude openrouter` 과 다른 OpenRouter 관련 모듈이 읽어 쓸 수 있게 합니다.

![1](/ko/image/mod/claude.4_1.webp)
:::

:::li Claude Code 실행하기
초기화가 끝나면 터미널에서 다음을 실행하세요:
```bash
x claude openrouter
```
x-cmd 가 Claude Code 프로세스에 다음 환경 변수를 자동으로 주입합니다:

- `ANTHROPIC_BASE_URL=https://openrouter.ai/api/v1` — 요청을 OpenRouter 게이트웨이로 보냅니다
- `ANTHROPIC_AUTH_TOKEN=<your OpenRouter Key>` — 공식 인증을 대체합니다
- `ANTHROPIC_MODEL` — 시작할 때 쓰는 기본 주 모델입니다
- `ANTHROPIC_SMALL_FAST_MODEL` — 서브에이전트가 쓰는 가벼운 모델입니다

한 번 실행되면 그 뒤로는 예전처럼 Claude Code 와 대화하면 됩니다. 파일 읽기·쓰기, 코드 검색, 터미널 명령, Agent Skills 같은 기능은 백엔드를 바꿔도 그대로입니다.
:::
::::

## 🧠 Claude Code 안에서 모델 바꾸기

OpenRouter 게이트웨이의 진짜 가치는 "엔드포인트 하나, 모델 여러 개"에 있습니다. 연결되면 Claude Code 를 재시작하지 않고도 내부 모델을 바꿀 수 있습니다:

- **실행 전에 지정**: `x openrouter init` 을 할 때 주 모델과 서브에이전트 모델을 고릅니다. 예를 들어 `anthropic/claude-sonnet-4.5`, `openai/gpt-5.4`, `google/gemini-2.5-pro`, `deepseek/deepseek-chat` 같은 것들입니다.
- **실행 중 전환**: Claude Code 대화에서 `/model` 명령으로 현재 세션에 쓸 모델을 고르면 전환이 바로 적용됩니다.
- **필요할 때 비교**: 같은 프로젝트 안에서도 하위 작업마다 다른 모델을 쓸 수 있습니다(예: 아키텍처 설계는 Claude, 코드 완성이나 가벼운 작업은 더 싼 Flash 모델).

전체 모델 카탈로그는 [openrouter.ai/models](https://openrouter.ai/models) 에 있으며, 가격, 컨텍스트 길이, 도구 호출 지원 여부 같은 필터로 거를 수 있습니다.

## ❓ 자주 묻는 질문 (FAQ)

### 💸 Q1: OpenRouter 를 쓰면 비용이 얼마인가요?

OpenRouter 는 투명한 토큰 기준 과금을 사용하며, 업체 API 를 직접 호출하는 것보다 대체로 비용 효율이 좋습니다. OpenRouter 콘솔에서 사용량과 비용을 실시간으로 확인할 수 있습니다.

### 🛠️ Q2: Claude Code 의 원래 기능에 영향을 주나요?

아니요. `x claude openrouter` 는 추론 엔진만 교체합니다. Claude Code 의 핵심 능력인 파일 작업, 코드 검색, 터미널 실행 등은 온전히 유지됩니다.

### 🚀 Q3: 어떤 모델이 저에게 가장 맞을까요?

필요한 것이 무엇이냐에 따라 달라집니다:
- 최신 기술 스택 지원이 필요 → **GPT-5**
- 코드 품질과 아키텍처를 가장 중시 → **Claude 4.5 Sonnet**
- 강한 다국어 지원이 필요 → **Gemini Pro**
- 오픈소스 생태계를 선호 → **Llama 3**

실제 프로젝트에서 여러 모델을 써 보고, 자신의 워크플로에 가장 잘 맞는 AI 짝을 찾아보시길 권합니다.
