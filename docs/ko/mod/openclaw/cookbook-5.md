---
url: /ko/mod/openclaw/cookbook-5.md
---

# Telegram 봇 설정하기

::: danger ⚠️ 보안 경고
OpenClaw(예전 Clawdbot)와 그 Agent 관련 기능에는 본질적인 위험이 따를 수 있습니다.<br>
Agent가 제어력을 잃거나 뜻대로 멈추지 않는 것을 막기 위해 X-CMD는 "안전 장치" 도구를 제공합니다: [`x gram`](https://x-cmd.com/mod/gram).

이 도구는 다음을 수행할 수 있는 "비상 브레이크" 역할을 합니다:
- 강제 종료: 관련 Agent 프로세스를 모두 즉시 종료;
- 데이터 보존: Agent의 메모리 데이터를 보관;
- 완전 정리: 자동 복구 위험을 없애기 위해 원래 실행 디렉터리를 제거.

관련 글: [[0201] Do not run OpenClaw as root! X-CMD v0.7.15 released: Kill all running Agents with a single command](https://x-cmd.com/blog/260201)
:::

이 튜토리얼은 openclaw 환경을 처음부터 세팅해 Telegram 봇을 채팅 진입점으로 연결하는 과정을 안내합니다.

## (1단계) Telegram 봇 만들기

1. [BotFather](https://t.me/botfather) 채널 추가

2. /newbot 명령을 보내고 안내에 따라 봇의 이름과 사용자 이름을 설정합니다("bot"으로 끝나야 합니다).
- 생성에 성공하면 BotFather가 API Token을 알려 줍니다. 복사해서 보관하세요.

![BotFather](/ko/image/mod/openclaw.5_1.webp)

## (2단계) openclaw 설치 및 설정

```bash
x openclaw --install
```

openclaw의 인터랙티브 초기화 설정으로 진입합니다

```bash
x openclaw onboard
```

사용할 AI 모델만 설정하면 됩니다

![초기화 설정](/ko/image/mod/openclaw.6_4.webp)

채팅 채널로 "Telegram"을 선택하고 Telegram 봇 토큰을 입력합니다.

![Telegram 채팅 채널 선택](/ko/image/mod/openclaw.5_2.webp)

필요에 따라 다른 설정도 추가합니다.

초기 설정이 끝나면 웹 Chat 인터페이스로 가서 메시지를 보내 AI 모델이 제대로 동작하는지 확인합니다.

![초기화 설정 완료, Web UI로 이동](/ko/image/mod/openclaw.6_6.webp)

참고: 위 UI 선택 화면이 나타나지 않는다면 서비스가 시작되지 않은 것입니다. 다음 명령을 실행해 서비스를 직접 시작하고 로그를 볼 수 있습니다.

```bash
# 정상적으로 시작되지 않으면 다음 명령을 실행하세요
x openclaw gateway --port 18789 --verbose # 터미널을 닫으면 서비스도 종료됩니다

# 서비스를 백그라운드에서 시작
x openclaw gateway --port 18789 --verbose & # 터미널을 닫아도 서비스는 계속 실행됩니다
```

터미널이나 웹에서 메시지를 보내 설정한 AI 모델이 제대로 동작하는지 확인합니다.

![메시지를 보내 AI 모델이 정상 작동하는지 테스트](/ko/image/mod/openclaw.6_7.webp)

## Telegram 봇을 openclaw와 페어링하기

- 기본적으로 openclaw 봇은 공개 봇이 아닙니다. 메시지를 통한 페어링을 거쳐야 정상적으로 쓸 수 있습니다.
1. Telegram 봇 채팅에서 /start를 보냅니다. 봇이 페어링 코드를 돌려줍니다. 안내에 따라 다음 명령을 실행하세요.
```bash
openclaw pairing approve telegram <code>
```
![Telegram 연결 코드](/ko/image/mod/openclaw.5_3.webp)

![openclaw 페어링 결과](/ko/image/mod/openclaw.5_4.webp)

2. 이제 모든 단계가 끝났습니다. AI 봇과 즐겁게 대화하며 시작하세요.

![채팅 시작](/ko/image/mod/openclaw.5_5.webp)


마지막으로, 자주 쓰는 명령어입니다:

```bash
openclaw gateway                 # 서비스 시작
openclaw gateway stop            # 서비스 중지
openclaw gateway restart         # 서비스 재시작
```
