---
url: /ko/mod/claw/cookbook-1.md
---

# Claude Code 를 위챗에 넣어 보세요 — 언제 어디서든 AI 가 일하게

openclaw 과 비교하면 `x claw` 에는 세 가지 뚜렷한 장점이 있습니다:

- **가볍고 효율적**: 순수 bash 로만 작성되어 크기가 작고 의존성이 없습니다 — 서버와 컨테이너 어디서나 빠르게 배포됩니다
- **안전하고 보안에 강함**: 네트워크 포트를 공개하지 않거나 방화벽 설정을 할 필요가 없습니다 — 소스에서 오는 보안 위험을 없앱니다
- **공식 구독과 호환**: 계정 정지 위험 없이 Claude Code, Gemini CLI, Codex 같은 공식 구독 플랜을 안전하게 쓸 수 있습니다

## 빠른 시작

### 1단계: 위챗에 연결하기

```bash
x weixin login
```

![weixin](/ko/image/mod/claw.1_2.webp)

QR 코드가 나타납니다 — 위챗으로 스캔하면 연결됩니다.

### 2단계: Claw 시작하기

```bash
x claw start
```

### 3단계: 사용 시작하기

위챗에서 Claude Code 에 메시지를 보내기만 하면 `x claw` 가 자동으로 수신하고 처리해 답합니다.

![run](/ko/image/mod/claw.1_3.webp)

## 자주 묻는 질문

### Q: 서비스가 예기치 않게 끊기면 어떻게 하나요?

`x claw` 에는 자동 재연결 메커니즘이 내장되어 있습니다 — 서비스가 복구되면 놓친 메시지를 데이터 손실 없이 이어서 받습니다.

### Q: AI 작업 기록은 어떻게 확인하나요?

`x claw` 는 모든 대화와 작업 결과를 로컬 워크스페이스의 `memory/` 디렉터리에 Markdown 파일로 저장합니다 — 언제든 열어 과거 기록을 확인할 수 있습니다.

### Q: Claude Code 같은 공식 구독을 쓰면 계정이 정지당하나요?

아니요. `x claw` 는 로컬에 설치된 Claude Code, Gemini CLI, Codex 같은 공식 명령을 불러와 작업을 수행합니다 — 이건 해당 공식 도구의 정상적인 사용이고 구독 약관을 위반하지 않습니다.

### Q: Claude Code 를 다른 모델로 쓰려면 어떻게 하나요?

Claude Code 를 **DeepSeek V4** 같은 다른 모델로 쓰고 싶다면 [연동 가이드](/ko/mod/claude/cookbook-5.md) 를 참고하세요.

### Q: Agent 엔진으로 Codex 나 Kimi CLI 를 쓰려면 어떻게 바꾸나요?

인터랙티브 설정 명령을 실행합니다:

```bash
x agent init
```

안내에 따라 사용할 엔진을 고르면 전환이 완료됩니다.
