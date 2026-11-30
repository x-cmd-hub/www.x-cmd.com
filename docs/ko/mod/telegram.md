---
url: /ko/mod/telegram.md
---
# x telegram

`x telegram`을 사용하여 Telegram 그룹이나 채널에 메시지를 전송합니다. 처음 사용할 때는 봇 토큰을 설정해야 합니다.


::: tip 그룹 봇 (x telegram bot)
용도: 그룹/채널로의 단방향 알림 (예: CI/CD 빌드 알림, 서버 모니터링 경보)

처음 사용할 때는 봇 토큰 설정이 필요합니다

설정 명령: x telegram --cfg token=&lt;token&gt;

설정 안내: https://core.telegram.org/bots#how-do-i-create-a-bot
:::

::: tip x claw를 개인 AI 어시스턴트로 통합합니다:
1. 봇 토큰 설정
2. Telegram 게이트웨이 서비스 시작: x telegram bot service start
3. Telegram으로 x claw 시작: x claw start --telegram
:::


## 예시

대화형 모드로 설정 초기화

```sh
x telegram init
```

그룹 봇의 토큰 설정

```sh
x telegram --cfg token=<token>
```

텍스트 메시지를 Telegram 그룹에 전송

```sh
x telegram send --text "x-cmd v1.0 released successfully"
```

텍스트 메시지를 Telegram 채널에 전송

```sh
x telegram send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

a.png 이미지를 Telegram 그룹에 전송

```sh
x telegram send --image --chatid "-967810017" --file_path ./a.png
```

Telegram 게이트웨이 서비스 시작

```sh
x telegram bot service start
```

게이트웨이 서비스 상태 보기

```sh
x telegram bot service status
```

게이트웨이 서비스 로그 보기

```sh
x telegram bot service log
```

게이트웨이 서비스 중지

```sh
x telegram bot service stop
```

## 사용법

```sh
x telegram [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--cfg` |  | Telegram 설정 관리 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--cur` | 현재 세션 기본값 관리 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x telegram send](/ko/mod/telegram/send.md) | Telegram 그룹 봇을 사용하여 메시지 전송(`x telegram bot send`와 동일) |
| [x telegram bot](/ko/mod/telegram/bot.md) | Telegram 그룹 봇을 사용하여 메시지 전송 |
| [x telegram listen](/ko/mod/telegram/listen.md) | Telegram 메시지 롱 폴링 |
| [x telegram parse](/ko/mod/telegram/parse.md) | Telegram 메시지를 파싱하고 미디어 파일을 자동 다운로드 |
| [x telegram init](/ko/mod/telegram/init.md) | 대화형 모드로 설정 초기화 |
| [x telegram react](/ko/mod/telegram/react.md) | Telegram 메시지를 수신 대기하고 지정된 모드에 따라 자동 응답 |
