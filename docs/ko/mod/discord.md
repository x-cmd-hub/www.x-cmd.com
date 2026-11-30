---
url: /ko/mod/discord.md
---
# x discord

x discord 를 사용하여 Discord 그룹에 메시지를 보냅니다. 처음 사용할 때는 webhook url 설정이 필요합니다.


::: tip Discord 그룹 봇의 webhook url 획득 안내: https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks
- 대화형 환경에서 `x discord init` 로 설정을 초기화할 수 있습니다. 설정은 로컬에 저장됩니다
- `x discord --cfg webhook=<webhook_url>` 명령을 실행하여 webhook url 을 추가합니다
:::


## 예시

텍스트 메시지를 discord 로 전송하기

```sh
x discord send <content>
```

## 사용법

```sh
x discord [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--cfg` |  | Discord 설정 관리하기 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--cur` | 현재 세션 기본값 관리 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x discord send](/ko/mod/discord/send.md) | 메시지 보내기 |
| [x discord bot](/ko/mod/discord/bot.md) | 메시지 보내기 |
| [x discord init](/ko/mod/discord/init.md) | 대화형 모드로 설정 초기화하기 |
