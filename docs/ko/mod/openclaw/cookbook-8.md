---
url: /ko/mod/openclaw/cookbook-8.md
---

# WxWork 로봇 설정하기

::: danger ⚠️ 보안 경고
OpenClaw(예전 Clawdbot)와 에이전트 관련 기능에는 특정 위험이 따를 수 있습니다.<br>에이전트가 제어력을 잃거나 계속 실행되는 것을 막기 위해 X-CMD는 "최후의 수단" 도구 [`x gram`](https://x-cmd.com/mod/gram)을 제공합니다.

이 도구는 "비상 브레이크" 역할을 하며 다음을 할 수 있습니다:
- 강제 회로 차단: 관련 에이전트 프로세스를 즉시 종료;
- 데이터 보존: 에이전트의 메모리 데이터를 보관;
- 완전 정리: 자동 복구 위험을 없애기 위해 원래 실행 디렉터리를 제거.

관련 글: [[0201] Do NOT use clawdbot openclaw on root! x-cmd releases 0.7.15, one command to kill all running Agents](https://x-cmd.com/blog/260201)
:::

이 튜토리얼은 OpenClaw를 처음부터 세팅하고, `@wecom/wecom-openclaw-plugin` 플러그인을 사용해 WxWork와 OpenClaw를 연결해, WxWork에서 곧바로 OpenClaw에 명령을 내리는 과정을 안내합니다.

## (1단계) WxWork 스마트 로봇 만들기

1. WxWork 클라이언트에서 "워크벤치" - "스마트 로봇"을 클릭한 뒤 "로봇 만들기" - "수동 생성"을 선택하고, API 모드로 생성합니다

![봇 생성](/ko/image/mod/openclaw.8_1.webp)
![API 모드를 선택해서 생성](/ko/image/mod/openclaw.8_2.webp)

2. "장 연결" 방식으로 생성하도록 선택하고 **Bot ID**와 **Secret**을 얻어 나중에 쓸 수 있도록 보관합니다

![Long Connection을 선택하고 자격 증명 받기](/ko/image/mod/openclaw.8_3.webp)

## (2단계) OpenClaw 설치 및 설정

대부분의 분들은 이미 OpenClaw를 설치하고 설정하셨을 테니 여기서는 다루지 않습니다. 아직 설치하거나 설정하지 않으셨다면 아래 링크의 안내를 참고하세요:

- [초기 설정](/ko/mod/openclaw/cookbook-2.md)

## (3단계) WxWork 채널 추가하기

얻어 둔 Bot ID와 Secret을 설정합니다

```bash
x qywx init
```

![봇 설정](/ko/image/mod/openclaw.8_4.webp)


WxWork에 연결합니다

```bash
x openclaw --setup qywx
```

![WxWork에 연결 중](/ko/image/mod/openclaw.8_5.webp)


로봇에게 메시지를 보내면 설정 키가 돌아옵니다. 그다음 다음 명령으로 로봇을 페어링하세요:

```bash
x openclaw pairing approve wecom <pairing code>
```

![페어링 성공 확인](/ko/image/mod/openclaw.8_6.webp)

페어링이 성공하면 이제 당신의 랑스터와 대화할 수 있습니다

![Lobster와 대화하기](/ko/image/mod/openclaw.8_7.webp)
