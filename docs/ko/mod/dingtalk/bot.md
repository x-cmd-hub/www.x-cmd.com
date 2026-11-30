---
url: /ko/mod/dingtalk/bot.md
---
# x dingtalk bot

Dingtalk 그룹 봇을 사용하여 메시지 전송

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x dingtalk bot send](#x-dingtalk-bot-send) | Dingtalk 그룹 봇을 사용하여 메시지 전송 |


### x dingtalk bot send

Dingtalk 그룹 봇을 사용하여 메시지 전송


- **예시**:

Dingtalk 그룹에 텍스트 메시지 전송

```sh
x dingtalk bot send --text "x-cmd 新版本发布成功"
```

Dingtalk 그룹에 markdown 유형 메시지 전송

```sh
x dingtalk bot send --markdown --title "A Test" "## x-cmd 新版本发布成功\n v1.0.0"
```

"Demo of Dingtalk" 제목의 메시지를 보내며 "https://x-cmd.com/mod/dingtalk" 로 링크됩니다

```sh
x dingtalk bot send --richtext --card "Demo of Dingtalk" "https://x-cmd.com/mod/dingtalk" 'https://www.x-cmd.com/data-image/mod/ps.webp'

```

- **사용법**:

```sh
x dingtalk bot send [OPTIONS] [FLAGS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--raw` |  | 원본 JSON 전송 |
| `--text` |  | 텍스트 유형 메시지 전송 |
| `--markdown` |  | markdown 유형 메시지 전송 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--link` | 링크 유형 메시지 전송 |
| `--richtext` | 리치 텍스트 유형 메시지 전송 |
| `--sing_action` | 전체 이동 ActionCard 메시지 전송 |
| `--multi_action` | 독립 이동 ActionCard 메시지 전송 |
