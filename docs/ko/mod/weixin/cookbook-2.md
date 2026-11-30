---
url: /ko/mod/weixin/cookbook-2.md
---

# WeChat 을 AI Agent 에 연결하기

`x weixin` 은 WeChat 봇 접근을 제공합니다. `x claw` 과 함께 쓰면 봇에 로그인하고 서비스를 시작한 뒤 WeChat 에서 AI Agent 와 바로 대화할 수 있습니다.

## WeChat 봇에 로그인하기

먼저 WeChat 봇 계정에 로그인합니다:

```bash
x weixin login
```

![x weixin login](/ko/image/mod/weixin_login.webp)

로그인에 성공하면 자격 증명이 로컬에 저장되므로, 다음부터 다시 로그인할 필요가 없습니다.

## 서비스 시작하기

다음 명령어로 WeChat 봇 서비스를 시작합니다:

```bash
x weixin bot service start
```

서비스는 백그라운드에서 실행됩니다.

## Claw 시작하기

다음으로 Claw 서비스를 시작합니다:

```bash
x claw start
```

## 사용해 보기

WeChat 에서 **WeChatClawBot** 에 메시지를 보내세요. `x claw` 이 자동으로 받아서 Claude Code 를 통해 처리하고 답장합니다.

![run](/ko/image/mod/claw.1_3.webp)
