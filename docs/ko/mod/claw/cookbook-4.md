---
url: /ko/mod/claw/cookbook-4.md
---

# 위챗 업무판을 AI 에이전트에 연결하기

`x qywx` 는 위챗 업무판 봇 접근을 제공합니다. `x claw` 와 함께 쓰면 위챗 업무판에서 AI 에이전트와 직접 대화할 수 있습니다.

## 위챗 업무판 봇 만들기

1. WxWork 클라이언트에서 "Workbench" - "Smart Robot" 을 클릭하고, "Create Robot" - "Manual Creation" 을 선택한 뒤 API 모드를 골라 만듭니다

![Create Robot](/ko/image/mod/openclaw.8_1.webp)
![Select API Mode to Create](/ko/image/mod/openclaw.8_2.webp)

2. "Long Connection" 모드로 만들 것을 선택하고 **Bot ID** 와 **Secret** 을 받아 나중에 쓸 수 있게 보관합니다

![Select Long Connection and Get Credentials](/ko/image/mod/openclaw.8_3.webp)

## 초기 설정

자격 증명을 설정합니다:

```bash
x qywx init
```

## 서비스 시작

```bash
x qywx abot service start
```

서비스는 백그라운드에서 실행됩니다.

## Claw 시작

```bash
x claw start
```

## 사용 시작

위챗 업무판에서 봇에 메시지를 보내세요. `x claw` 가 Claude Code 를 통해 자동으로 수신하고 처리해 답합니다.
