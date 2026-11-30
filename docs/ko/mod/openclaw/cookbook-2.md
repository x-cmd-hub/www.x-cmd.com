---
url: /ko/mod/openclaw/cookbook-2.md
---

# 설정 1: 대형 언어 모델에 연결하고 관리 페이지부터 빠르게 쓰기

::: danger ⚠️ 보안 경고
OpenClaw(예전 Clawdbot)와 그 Agent 관련 기능에는 본질적인 위험이 따를 수 있습니다.<br>
Agent가 제어력을 잃거나 뜻대로 멈추지 않는 것을 막기 위해 X-CMD는 "안전 장치" 도구를 제공합니다: [`x gram`](https://x-cmd.com/mod/gram).

이 도구는 다음을 수행할 수 있는 "비상 브레이크" 역할을 합니다:
- 강제 종료: 관련 Agent 프로세스를 모두 즉시 종료;
- 데이터 보존: Agent의 메모리 데이터를 보관;
- 완전 정리: 자동 복구 위험을 없애기 위해 원래 실행 디렉터리를 제거.

관련 글: [[0201] Do not run OpenClaw as root! X-CMD v0.7.15 released: Kill all running Agents with a single command](https://x-cmd.com/blog/260201)
:::

설정 자체는 어렵지 않습니다. 인내심만 좀 필요할 뿐입니다 ~ 전체 과정을 더 체계적이고 이해하기 쉽게 만들기 위해, 설정을 두 개의 큰 영역으로 나눴습니다:

1. AI 두뇌에 연결하려면, 대형 언어 모델 접근을 위한 인증을 설정해야 합니다.
2. 소셜 소프트웨어에서 정보를 받으려면, 소셜 소프트웨어 로그인 인증을 설정해야 합니다.

이번 튜토리얼은 먼저 1단계를 완료하도록 도와줍니다. 이 단계가 끝나면 터미널이나 웹 인터페이스에서 테스트 메시지를 빠르게 보낼 수 있어 첫 번째 이룬 거리를 달성하고, 그다음에 소셜 소프트웨어를 연동하면 됩니다.

조금 더 복잡한 두 번째 단계는 반드시 필요한 것은 아닙니다 -- 직접 관리 페이지로 메시지를 보내는 서버를 소유하고 있다면요.
<!--

## Configure openai, claude, gemini API KEY

```bash
x openclaw setup --openai <key>
x openclaw setup --gemini <key>
x openclaw setup --glm <key>
x openclaw setup --kimi <key>
``` -->

## 공식 마법사로 설정하기

```bash
x openclaw onboard
```

### 1. 설정 모드 선택

실행하면 약관을 읽고 동의하게 되고, 두 가지 옵션이 보입니다:

*   **Quickstart**: 권장 옵션입니다. 핵심 설정만 자동으로 안내하며, 나중에 `x openclaw configure`로 변경할 수 있습니다.
*   **Manual**: 세부 항목을 직접 조정하려는 고급 사용자에게 적합합니다.

여기서는 **Quickstart**를 선택하겠습니다.

### 2. 사용할 AI 모델 고르기

API 계정 상태에 맞춰 해당 제공자(OpenAI, Gemini, Claude, Kimi 등)와 구체적인 모델 종류를 선택합니다.

![Configure Model](/ko/image/mod/openclaw.2_1.webp)

### 3. 소셜 소프트웨어 설정 건너뛰기(선택)

마법사가 소셜 소프트웨어를 설정할지 물어봅니다. 빠른 진행을 위해 이 단계는 일단 **건너뛰고**, 웹 인터페이스를 먼저 가동하는 데 집중하겠습니다.

![Social Software Configuration](/ko/image/mod/openclaw.6_5.webp)

### 4. 스킬과 훅 설정하기

마법사 과정에서 미리 설정된 "스킬"을 구성할지 묻습니다.

*   **스킬 설치**: 그대로 확인하면 됩니다. 마법사가 보통 어떤 패키지 매니저를 쓸지 묻는데, Node.js가 설치되어 있다면 **npm**을 선택하세요.
*   **기능 선택**: 설명을 보고 원하는 스킬을 고를 수도 있고, 바로 건너뛸 수도 있습니다(대화 중 나중에 언제든 설치할 수 있습니다).

![Configure Skills](/ko/image/mod/openclaw.2_2.webp)

마법사는 마지막으로 다음 세 가지 중요한 플러그인을 켤지 묻습니다. 셋 다 켜는 것을 권장합니다:

*   **`boot-md` (부팅 가이드)**: 봇이 시작할 때마다 Markdown 텍스트를 자동으로 불러옵니다. 여기엔 직접 만든 규칙, 선호 설정, 프로젝트 배경을 쓸 수 있습니다.
*   **`command-logger` (명령 로그)**: 터미널에서 수행한 주요 작업을 기록합니다. 문제 해결과 나중에 되짚기에 매우 유용합니다.
*   **`session-memory` (세션 메모리)**: 대화 상태를 저장해, 재시작 후에도 봇이 이전 맥락을 "기억"할 수 있게 합니다.

## 게이트웨이 시작하기

설정이 끝나면 다음 명령을 실행해 서비스를 시작합니다:

```bash
x openclaw gateway
```

![Start Gateway](/ko/image/mod/openclaw.2_3.webp)

시스템이 Linux인데 systemd가 설치되어 있지 않다면, 다음 명령으로 서비스를 시작할 수 있습니다:

```bash
x openclaw start
```

이제 첫 번째 이룬 거리를 달성했습니다! 브라우저를 열고 http://127.0.0.1:18789/chat 으로 방문하세요. 이제 웹 페이지에서 AI 도우미와 함께 일하기 시작할 수 있습니다.

## SSL로 서버 보호하기

독립 서버에 있고 도메인을 소유하고 있다면, certbot으로 SSL 인증서를 서명해 서버를 보호할 수 있습니다.

```bash
# certbot 설치
x env use certbot
certbot
```
