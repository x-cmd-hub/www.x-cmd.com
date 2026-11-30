---
url: /ko/mod/openclaw/cookbook-4.md
---

# 🚀 빠르게 시작하기: WhatsApp에서 OpenClaw 사용하기

::: danger ⚠️ 보안 경고
OpenClaw(예전 Clawdbot)와 그 Agent 관련 기능에는 본질적인 위험이 따를 수 있습니다.<br>
Agent가 제어력을 잃거나 뜻대로 멈추지 않는 것을 막기 위해 X-CMD는 "안전 장치" 도구를 제공합니다: [`x gram`](https://x-cmd.com/mod/gram).

이 도구는 다음을 수행할 수 있는 "비상 브레이크" 역할을 합니다:
- 강제 종료: 관련 Agent 프로세스를 모두 즉시 종료;
- 데이터 보존: Agent의 메모리 데이터를 보관;
- 완전 정리: 자동 복구 위험을 없애기 위해 원래 실행 디렉터리를 제거.

관련 글: [[0201] Do not run OpenClaw as root! X-CMD v0.7.15 released: Kill all running Agents with a single command](https://x-cmd.com/blog/260201)
:::

WhatsApp에서 항상 켜져 있는 AI 도우미가 필요하신가요? 코드 작성 도와주기, 문서 번역하기, 단순한 대화든 상관없이 **OpenClaw**(예전 Clawdbot)는 WhatsApp Web 프로토콜을 통해 대형 모델 능력을 휴대폰에 즉각 통합해 줍니다.

이 튜토리얼은 지루한 이론을 건너뛰고 바로 실전에 들어갑니다.

## 🛠️ 첫 번째 단계: clawdbot/openclaw 설치하기

clawdbot/openclaw를 더 잘 쓰도록 openclaw 모듈을 만들었습니다. 한 번의 명령으로 설치하고 쓸 수 있습니다:

```bash
x openclaw --install
```

이 명령은 openclaw뿐 아니라 openclaw를 실행하는 데 필요한 일반 명령줄 도구(송수신 도구 등)도 함께 설치합니다. 게다가 macOS를 쓰고 있다면 brew로 macOS 전용 도구도 설치합니다.

> brew가 없다면 `x i brew`를 실행해 brew를 빠르게 설치할 수 있습니다.

---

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

API 계정 상태에 맞춰 해당 제공자(OpenAI, Gemini, Claude, Kimi 등)와 구체적인 모델 버전을 선택합니다.

![Configure Model](/ko/image/mod/openclaw.2_1.webp)

### 3. WhatsApp 연결하기(QR 코드를 스캔해 로그인)

이 단계에서 WhatsApp를 선택하면 터미널에 QR 코드가 표시됩니다. 휴대폰에서 WhatsApp를 열고 -> **설정** -> **연결된 기기** -> **기기 연결**로 이동한 뒤, 터미널의 QR 코드를 스캔하세요.
스캔이 성공하면 터미널에 `WhatsApp logged in`이라는 안내가 표시됩니다.

![Configure Model](/ko/image/mod/openclaw.5_2.webp)

### 4. 스킬과 훅 설정하기

마법사 과정에서 미리 설정된 "스킬"을 구성할지 묻습니다.

*   **스킬 설치**: 그대로 확인하면 됩니다. 마법사가 보통 어떤 패키지 매니저를 쓸지 묻는데, Node.js가 설치되어 있다면 **npm**을 선택하세요.
*   **기능 선택**: 설명을 보고 원하는 스킬을 고를 수도 있고, 건너뛸 수도 있습니다(대화 중 나중에 언제든 설치할 수 있습니다).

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

시작되면 이제 WhatsApp에서 AI 도우미와 대화할 수 있습니다.

![Connect test](/ko/image/mod/openclaw.4_1.webp)

---

## ❓ 자주 묻는 질문(FAQ)

| 질문 | 해결 방법 |
| :------- | :------- |
| **QR 코드가 깨진 문자로 표시되나요?** | 터미널 창을 크게 해 보거나, UTF-8을 지원하는 터미널(예: iTerm2, VS Code Terminal)로 바꿔 보세요. |
| **자주 연결이 끊기나요?** | OpenClaw가 돌아가는 기기가 절전 모드로 들어가지 않고, 네트워크 연결이 안정적인지 확인하세요. |
| **봇이 응답하지 않나요?** | `x openclaw serve` 로그를 확인하세요. 그룹 채팅이라면 기본적으로 봇을 **@멘션**해야 응답이 발생합니다. |
