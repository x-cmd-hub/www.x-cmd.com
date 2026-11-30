---
url: /ko/mod/claw/cookbook-5.md
---

# Telegram 을 AI 에이전트에 연결하기

`x telegram` 는 Telegram 봇 접근을 제공합니다. `x claw` 와 함께 쓰면 Telegram 에서 AI 에이전트와 직접 대화할 수 있습니다.

## Telegram 봇 만들기

1. [BotFather](https://t.me/botfather) 채널을 추가합니다

2. /newbot 명령을 보내고 안내에 따라 봇의 이름과 사용자 이름을 정합니다(반드시 "bot" 으로 끝나야 합니다).
- 봇이 만들어지면 BotFather 가 API Token 을 알려줍니다. 복사해 보관하세요.

![BotFather](/ko/image/mod/openclaw.5_1.webp)

## 초기 설정

토큰을 설정합니다:

```bash
x telegram init
```

## 서비스 시작

```bash
x telegram bot service start
```

서비스는 백그라운드에서 실행됩니다.

## Claw 시작

```bash
x claw start
```

## 사용 시작

Telegram 에서 봇에 메시지를 보내세요. `x claw` 가 Claude Code 를 통해 자동으로 수신하고 처리해 답합니다.
