---
url: /ko/mod/dingtalk.md
---
# x dingtalk

x dingtalk을 사용하여 Dingtalk 그룹에 메시지를 전송합니다. 첫 사용 시 webhook url 구성이 필요합니다.


::: tip Dingtalk 그룹 봇의 webhook url 획득 안내: https://open.dingtalk.com/document/orgapp/custom-robot-access#title-jfe-yo9-jl2
- 대화형 환경에서는 `x dingtalk init` 로 초기화 설정을 할 수 있습니다. 설정은 로컬에 저장됩니다.
- `x dingtalk --cfg webhook=<webhook_url>` 명령을 실행해 webhook url 을 추가할 수도 있습니다.
:::


## 예시

webhook url 설정

```sh
x dingtalk --cfg webhook=<webhook>
```

Dingtalk 그룹에 텍스트 메시지 전송

```sh
x dingtalk send --text "x-cmd 新版本发布成功"
```

Dingtalk 그룹에 markdown 유형 메시지 전송

```sh
x dingtalk send --markdown --title "A Test" "## x-cmd 新版本发布成功\n v1.0.0"
```

"Demo of Dingtalk" 제목의 메시지를 보내며 "https://x-cmd.com/mod/dingtalk" 로 링크됩니다

```sh
x dingtalk send --richtext --card "Demo of Dingtalk" "https://x-cmd.com/mod/dingtalk" 'https://www.x-cmd.com/data-image/mod/ps.webp'

```

## 사용법

```sh
x dingtalk [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--cfg` |  | Dingtalk 설정 관리 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--cur` | 현재 세션 기본값 관리 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x dingtalk send](/ko/mod/dingtalk/send.md) | Dingtalk 그룹 봇을 사용하여 메시지 전송 (`x dingtalk bot send` 와 동일) |
| [x dingtalk bot](/ko/mod/dingtalk/bot.md) | Dingtalk 그룹 봇을 사용하여 메시지 전송 |
| [x dingtalk init](/ko/mod/dingtalk/init.md) | 대화형 모드로 설정 초기화 |
