---
url: /ko/mod/claude/cookbook-11.md
---

# Claude Code 를 Gemini 3.0 모델로 전환하기 튜토리얼 - x claude router 설정 가이드

::: warning 중요 안내
**claude-code-router 는 더 이상 동작하지 않습니다.** Claude Code 는 2.x 버전에서 내부 인증 로직을 바꿨지만, claude-code-router 는 이에 맞춰 수정되지 않았습니다. 프로젝트의 마지막 코드 변경은 2026-01-06 이었고, 현재는 유지보수가 중단된 것으로 보입니다.

자세한 내용은 [claude-code-router GitHub Issue](https://github.com/musistudio/claude-code-router/issues) 를 참고하세요.
:::

**`x claude router`** 는 [claude-code-router](https://github.com/musistudio/claude-code-router) 를 통합해, Claude Code 가 Anthropic 모델에만 머무르지 않고 Gemini 3.0 에 연결될 수 있게 합니다.

## 1단계: Gemini API Key 받기

Gemini 3.0 을 경험하려면 먼저 키가 필요합니다:

1.  [Google AI Studio 플랫폼](https://aistudio.google.com/app/api-keys) 에 접속해 Google 계정으로 로그인합니다.
2.  **"Get API key"** 를 클릭해 키를 만듭니다.
    *   *Google 은 Gemini 계열에 무료 등급을 제공해서, 대부분의 개인 개발자 코딩 요구를 충족하기에 충분합니다.*
    *   *현재 Gemini API 의 gemini-3-pro-preview 에는 무료 등급이 없습니다. Gemini 3.0 을 계속 경험하려면 Google 계정을 유료 계정으로 업그레이드해야 합니다.*

## 2단계: 라우팅 전략 설정하기

API Key 를 발급받은 뒤 아래 단계를 따라 설정을 마치면 됩니다.

```bash
# 1. Gemini API 키 설정
x gemini init
# x-cmd -> x gemini --cfg apikey="<your_api>" 로도 Gemini API Key 를 설정할 수 있습니다

# 2. claude code 가 Gemini 3.0 모델을 쓰도록 설정
x claude router setup --gemini gemini-3-pro-preview
```

## 3단계: Claude Code 실행!

모든 준비가 끝났습니다. 이제 "지구상에서 가장 강한" 능력을 목격할 차례입니다.

```bash
# 실행! Gemini 3.0 이 당신의 Claude Code 를 정식으로 인수받게 하세요
x claude router code
```
