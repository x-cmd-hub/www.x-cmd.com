---
url: /ko/mod/qywx.md
---
# x qywx

x qywx 를 사용하여 WXwork 메시지를 보내고 수신합니다.


::: tip 웹훅 봇 (x qywx bot)
용도: 그룹에 대한 단방향 알림, 예를 들어 CI/CD 빌드 알림 (GitHub Actions), 서버 모니터링 경고

설정: https://x-cmd.com/mod/qywx/cookbook-1
:::

::: tip 지능형 봇 (x qywx abot)
용도: WebSocket 백그라운드 리스너 서비스를 통해 메시지를 보내고 수신합니다

최초 설정에는 bot_id 와 bot_secret 가 필요합니다 (WXwork 오픈 플랫폼에서 애플리케이션을 생성하여 획득)

설정 명령: x qywx --cfg bot_id=&lt;id&gt; bot_secret=&lt;secret&gt;
:::

::: tip claw 와 통합하여 개인 AI 어시스턴트로 사용:
1. bot_id 와 bot_secret 를 설정합니다
2. WXwork 백그라운드 리스너 서비스를 시작합니다: x qywx abot service start
3. x claw 를 시작하여 WXwork 와 통합합니다: x claw start --qywx
:::


## 예시

대화형 모드에서 설정 초기화

```sh
x qywx init
```

WXwork 그룹에 텍스트 메시지 보내기

```sh
x qywx send --text "x-cmd 新版本发布成功"
```

지능형 봇을 사용하여 텍스트 메시지 보내기

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

지능형 봇 리스너 서비스를 시작합니다

```sh
x qywx abot service start
```

리스너 서비스를 중지합니다

```sh
x qywx abot service stop
```

대화형 REPL 모드를 시작하여 메시지를 명령으로 실행하고 출력을 반환합니다

```sh
x qywx react --runner repl
```

## 사용법

```sh
x qywx [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--cfg` |  | Qywx 설정 관리 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--cur` | 현재 세션 기본값 관리 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x qywx send](/ko/mod/qywx/send.md) | WXwork 그룹 봇을 사용하여 메시지 보내기 (`x qywx bot send` 와 동일) |
| [x qywx bot](/ko/mod/qywx/bot.md) | WXwork 그룹 봇을 사용하여 메시지 보내기 |
| [x qywx abot](/ko/mod/qywx/abot.md) | WXwork 지능형 봇을 사용하여 메시지를 보내고 리스너 서비스를 관리합니다 |
| [x qywx react](/ko/mod/qywx/react.md) | WXwork 메시지를 수신 대기하고 지정된 모드에 따라 자동으로 응답합니다 |
| [x qywx listen](/ko/mod/qywx/listen.md) | WebSocket 장기 연결을 통해 WXwork 메시지를 수신 대기합니다 |
| [x qywx init](/ko/mod/qywx/init.md) | 대화형 모드를 사용하여 설정 초기화 |
