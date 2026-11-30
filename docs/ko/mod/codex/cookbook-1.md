---
url: /ko/mod/codex/cookbook-1.md
---

# `x codex` - Codex 를 진입 장벽 없이 사용하고, 명령 하나로 DeepSeek/Kimi/Zhipu 를 연결해 터미널을 지능형 프로그래밍 어시스턴트로 바꾸세요!

이 가이드를 따라가면 몇 분 안에 x codex 의 주요 기능을 이해하고 OpenAI Codex 로 빠르게 시작해 지능형 AI 프로그래밍 에이전트의 강력한 능력을 경험할 수 있습니다.

## 1. 진입 장벽 제로! OpenAI Codex 자동 설치와 실행

::: tip
Codex 를 직접 설치할 필요가 없습니다
:::

**Codex 를 직접 설치할 필요가 없습니다.** x codex 명령을 실행하면 x-cmd 가 현재 환경에 Codex 가 설치돼 있는지 자동으로 확인합니다.
아직 설치되지 않았다면 x-cmd 가 자동으로 내려받아 설치하고 설정까지 해 줍니다. 과정 전체에 수동 조작이 필요 없습니다. Node.js 를 직접 설치하거나 의존성 설치를 처리할 필요도 없습니다.

## 2. 모델 자유! ChatGPT, DeepSeek, Kimi, Zhipu 등 AI 모델 연결하기

### ChatGPT 모델 연결하기

Codex 는 기본적으로 ChatGPT 계열 모델(예: gpt-5-codex, gpt-5 등)을 사용합니다. 이 모델을 쓰려면 ChatGPT 계정으로 로그인하거나 API Key 를 설정해야 합니다.

로그인 방법: x codex 를 처음 실행하면 시스템이 자동으로 로그인을 요구합니다. 아래 두 가지 방법 중 하나를 고를 수 있습니다:

::::ul
:::li ChatGPT 계정 로그인
ChatGPT Plus 나 Team 구독 사용자에게 적합합니다. ChatGPT 계정으로 로그인하면 되므로 추가 설정이 필요 없습니다
:::

:::li API Key 연결
개발자와 기업 사용자에게 적합합니다. 실제 사용량에 따라 과금되며, 더 높은 동시성과 호출 할당량을 제공합니다
:::
::::

![1](/ko/image/mod/codex.1_1.webp)

로그인이 끝나면 자격 증명이 자동으로 암호화되어 로컬에 저장됩니다. 이후에는 다시 로그인할 필요가 없고, 시스템이 저장된 자격 증명 정보를 자동으로 읽어 씁니다.

### DeepSeek/Kimi 등 다른 모델 연결하기

::: warning 중요 안내
Codex v0.80.0+ 부터 Codex 는 Responses API 를 단일 추론 인터페이스로 쓰고 더 이상 chat/completions API 를 지원하지 않습니다. 목표 모델이 Responses API 를 지원하지 않는다면(예: DeepSeek), 아래 방법 중 하나를 사용하세요:

1. **버전 다운그레이드**: `x env use codex=v0.80.0` 으로 더 낮은 버전으로 낮춰 쓰세요
2. **다른 방법**: 목표 모델과 함께 Claude Code 를 사용하세요

관련 토론:
- [x-cmd/issues/363](https://github.com/x-cmd/x-cmd/issues/363)
- [openai/codex/discussions/7782](https://github.com/openai/codex/discussions/7782)
:::

ChatGPT 계열 모델 외에도 x codex 는 다른 AI 모델을 Codex 의 백엔드 구동부로 연결할 수 있습니다.

예를 들어 Codex 를 DeepSeek 모델로 바꾸는 것은 간단합니다:
```bash
x deepseek init
x codex ds
```

![2](/ko/image/mod/codex.1_2.webp)

위 명령을 실행하면 Codex 가 자동으로 DeepSeek 모델로 대화와 코딩 지원을 진행합니다. 마찬가지로 필요에 따라 Kimi, Zhipu 같은 다른 모델도 연결할 수 있습니다.

::: info
더 자세한 모델 연결 방법은 해당 문서를 참고하세요
:::

더 자세한 모델 연결 방법은 해당 문서를 참고하세요:
- [DeepSeek 모델 연결](/ko/mod/codex/cookbook-2.md)

## 3. AI 스킬 확장! x-cmd 로 Codex Agent Skills 관리하기

Codex 는 공식적으로 Agent Skills 메커니즘을 지원합니다. 확장 Skill 을 통해 브랜드 가이드라인을 따르는 기술 문서 작성, 고급 데이터 분석, 베스트 프랙티스에 따른 코드 리뷰 같은 구체적인 복잡한 작업을 Codex 가 더 잘 처리할 수 있습니다. 이 Skill 들은 `x codex` 모듈의 `skill` 명령으로 관리할 수 있습니다. 대표적인 사용 예시는 다음과 같습니다.

1. 사용 가능한 전문 스킬(Skills) 조회: `x codex skill ll` 명령으로 **x-cmd 플랫폼과 커뮤니티가 공유하는 Agent Skills** 목록을 조회할 수 있습니다.
2. Claude Code 에 전문 스킬 추가: 필요한 스킬을 정한 다음 `x codex skill use` 명령으로 원격 저장소나 로컬 경로에서 빠르게 설치합니다.

`x codex skill` 에 대해 더 많은 내용은 다음 문서를 참고하세요:
- [x codex skill - AI 에이전트 전문 스킬 관리](/ko/mod/codex.md)
