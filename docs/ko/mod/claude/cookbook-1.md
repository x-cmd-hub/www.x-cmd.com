---
url: /ko/mod/claude/cookbook-1.md
---

# Claude Code 빠른 시작 가이드 - x claude 튜토리얼

이 가이드를 따라가면 몇 분 안에 x claude 의 주요 기능을 이해하고 Claude Code 로 빠르게 시작해서 지능형 AI 프로그래밍 에이전트의 능력을 경험할 수 있습니다.

## 1. 진입 장벽 제로! Claude Code 자동 설치와 실행

**Claude Code 를 직접 설치할 필요가 없습니다.** x claude 명령을 실행하면 x-cmd 가 현재 환경에 Claude Code 가 설치돼 있는지 자동으로 확인합니다.
아직 설치되지 않았다면 x-cmd 가 자동으로 내려받아 설치하고 설정까지 해 줍니다. 과정 전체에 수동 조작이 필요 없습니다. Node.js 를 직접 설치하거나 의존성 설치를 처리할 필요도 없습니다.

## 2. 모델 자유! Claude, DeepSeek, Gemini, ChatGPT, Kimi, GLM 등 AI 모델 연결하기

### Claude 공식 모델 연결하기

Claude Code 는 기본적으로 Anthropic 의 Claude 계열 모델(예: Claude Sonnet 4.5, Claude Opus 4.1 등)을 사용합니다. 이 모델을 쓰려면 Claude 계정으로 로그인해야 합니다.

- 로그인 방법: x claude 를 처음 실행하면 시스템이 자동으로 로그인을 요구합니다. 둘 중 하나를 고를 수 있습니다.
    * Claude.ai 계정(권장): 개인 구독 사용자에게 적합합니다. Claude.ai 계정으로 로그인하면 되므로 추가 설정이 필요 없습니다.
    * Claude Console 계정: 개발자와 기업 사용자에게 적합합니다. API Key 로 로그인하고 실제 사용량에 따라 과금되어, 더 유연한 결제 방식과 더 넉넉한 사용량이 제공됩니다.

![1](/ko/image/mod/claude.1_1.webp)

로그인이 끝나면 자격 증명이 자동으로 암호화되어 로컬에 저장됩니다. 이후에는 다시 로그인할 필요가 없고, 시스템이 저장된 자격 증명 정보를 자동으로 읽어 씁니다.

### DeepSeek/Gemini 등 다른 모델 연결하기

Claude 계열 모델 외에도 x claude 는 다른 AI 모델을 Claude Code 의 백엔드 구동부로 연결할 수 있습니다.

예를 들어 Claude Code 를 DeepSeek 모델로 바꾸는 것은 간단합니다:
```bash
x deepseek init
x claude ds
```

![2](/ko/image/mod/claude.1_2.webp)

위 명령을 실행하면 Claude Code 가 자동으로 DeepSeek 모델로 대화와 코딩 지원을 진행합니다. 마찬가지로 필요에 따라 Gemini, Kimi, Zhipu 같은 다른 모델도 연결할 수 있습니다.

더 자세한 모델 연결 방법은 해당 문서를 참고하세요:
- [GLM 모델 연결](/ko/mod/claude/cookbook-2.md)
- [DeepSeek 모델 연결](/ko/mod/claude/cookbook-5.md)

## 3. 터미널의 기본기! Claude Code 대화에서 x-cmd 호출하기

Claude Code 에는 터미널 명령 실행 기능이 내장되어 있습니다. 대화에서 `x` 명령을 직접 불러와 시스템 작업이나 스크립트를 수행할 수 있습니다. 구체적인 방법은 다음과 같습니다.

![3](/ko/image/mod/claude.1_3.webp)

1. Claude Code 대화에서 `!` 키를 입력해 Bash 모드(Bash mode)로 전환합니다.
2. 대화 상자에 실행하려는 `x` 명령(예: `x ip` 명령)을 계속 입력합니다. Enter 를 누르면 Claude Code 가 터미널 환경에서 명령을 실행하고, 출력 내용을 대화 컨텍스트에 자동으로 포함시켜 분석, 서식화, 후처리를 이어 갑니다.

대화에서 x-cmd 를 언급하면 Claude Code 가 먼저 명령줄을 호출해 작업을 스스로 수행하게 할 수도 있습니다:

```bash
> x-cmd 로 네트워크 인터페이스 정보를 가져와 분석하세요
```

Claude Code 는 지시에 따라 명령을 생성하고 실행한 뒤 구조화된 결과를 돌려줍니다.

## 4. AI 스킬 확장! x-cmd 로 Claude Agent Skills 관리하기

Claude Code 는 Agent Skills 메커니즘을 지원합니다. 확장 Skill 을 통해 브랜드 가이드라인을 따르는 기술 문서 작성, 고급 데이터 분석, 베스트 프랙티스에 따른 코드 리뷰 같은 구체적인 복잡한 작업을 Claude Code 가 더 잘 처리할 수 있습니다. 이 Skill 들은 `x claude` 모듈의 `skill` 명령으로 관리할 수 있습니다. 대표적인 사용 예시는 다음과 같습니다.

1. 사용 가능한 전문 스킬(Skills) 조회: `x claude skill ll` 명령으로 **x-cmd 플랫폼과 커뮤니티가 공유하는 Agent Skills** 목록을 조회할 수 있습니다.
2. Claude Code 에 전문 스킬 추가: 필요한 스킬을 정한 다음 `x claude skill use` 명령으로 원격 저장소나 로컬 경로에서 빠르게 설치합니다.

![4](/ko/image/mod/claude.1_4.webp)

> 중요: 설치가 끝나면 새 Agent Skills 가 성공적으로 로드되고 활성화되도록 Claude Code 를 반드시 다시 시작하세요.

`x claude skill` 에 대해 더 많은 내용은 다음 문서를 참고하세요:
- [x claude skill - AI 에이전트 전문 스킬 관리](/ko/mod/claude.md)
