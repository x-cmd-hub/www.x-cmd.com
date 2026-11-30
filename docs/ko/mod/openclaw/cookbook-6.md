---
url: /ko/mod/openclaw/cookbook-6.md
---

# Feishu 봇 설정하기

::: danger ⚠️ 보안 경고
OpenClaw(예전 Clawdbot)와 그 Agent 관련 기능에는 본질적인 위험이 따를 수 있습니다.<br>
Agent가 제어력을 잃거나 뜻대로 멈추지 않는 것을 막기 위해 X-CMD는 "안전 장치" 도구를 제공합니다: [`x gram`](https://x-cmd.com/mod/gram).

이 도구는 다음을 수행할 수 있는 "비상 브레이크" 역할을 합니다:
- 강제 종료: 관련 Agent 프로세스를 모두 즉시 종료;
- 데이터 보존: Agent의 메모리 데이터를 보관;
- 완전 정리: 자동 복구 위험을 없애기 위해 원래 실행 디렉터리를 제거.

관련 글: [[0201] Do not run OpenClaw as root! X-CMD v0.7.15 released: Kill all running Agents with a single command](https://x-cmd.com/blog/260201)
:::

이 튜토리얼은 OpenClaw 환경을 처음부터 세팅하고, `@m1heng-clawd/feishu` 플러그인을 연동해 Feishu를 OpenClaw에 연결해, Feishu에서 곧바로 OpenClaw를 제어할 수 있도록 하는 과정을 안내합니다.

## (1단계) Feishu 봇 만들기

1. Feishu 개발자 콘솔에 접속합니다

https://open.feishu.cn/document/develop-an-echo-bot/introduction

2. 봇 애플리케이션을 만들고 공개합니다

![봇 애플리케이션 생성](/ko/image/mod/openclaw.6_1.webp)

3. 애플리케이션을 확인해 AppID와 App Secret을 얻습니다

![AppID와 App Secret 가져오기](/ko/image/mod/openclaw.6_2.webp)

4. 나중에 쓸 수 있도록 AppID와 App Secret을 기록해 둡니다

![AppID와 App Secret 기록하기](/ko/image/mod/openclaw.6_3.webp)

## (2단계) OpenClaw 설치 및 설정

```bash
x openclaw --install
```

OpenClaw의 인터랙티브 초기화 설정으로 진입합니다

```bash
openclaw onboard
```

사용할 AI 모델만 설정하면 됩니다

![초기화 설정](/ko/image/mod/openclaw.6_4.webp)

채팅 채널은 "지금 건너뛰기"를 선택합니다

![채팅 채널 선택](/ko/image/mod/openclaw.6_5.webp)

필요에 따라 다른 설정도 추가합니다

초기 설정이 끝나면 웹 Chat 인터페이스로 가서 메시지를 보내 AI 모델이 제대로 동작하는지 확인합니다.

![초기화 설정 완료, Web UI로 이동](/ko/image/mod/openclaw.6_6.webp)

참고: 위 선택 UI가 나타나지 않는다면 서비스가 시작되지 않은 것입니다. 다음 명령을 실행해 서비스를 직접 시작하고 로그를 볼 수 있습니다:

```bash
openclaw gateway --port 18789 --verbose
```

터미널이나 웹에서 메시지를 보내 설정한 AI 모델이 제대로 동작하는지 확인합니다.

![메시지를 보내 AI 모델이 정상 작동하는지 테스트](/ko/image/mod/openclaw.6_7.webp)

## (3단계) `@m1heng-clawd/feishu` 플러그인 설치하고 Feishu 채널 추가하기

```bash
openclaw plugins install @m1heng-clawd/feishu
```

얻어 둔 AppID와 App Secret을 설정합니다

```bash
openclaw config set channels.feishu.appId "cli_xxxxx"
openclaw config set channels.feishu.appSecret "your_app_secret"
openclaw config set channels.feishu.enabled true
```

![Feishu 봇 파라미터 설정](/ko/image/mod/openclaw.6_8.webp)

변경 사항을 적용하려면 재시작합니다

```bash
openclaw gateway restart
```

Feishu에서 봇 애플리케이션을 찾아 대화를 시작합니다

![Feishu에서 봇 애플리케이션을 찾아 대화 시작](/ko/image/mod/openclaw.6_9.webp)

![채팅 시작하기](/ko/image/mod/openclaw.6_10.webp)

마지막으로, 자주 쓰는 명령어입니다:

```bash
openclaw gateway                 # 서비스 시작
openclaw gateway stop            # 서비스 중지
openclaw gateway restart         # 서비스 재시작
```
