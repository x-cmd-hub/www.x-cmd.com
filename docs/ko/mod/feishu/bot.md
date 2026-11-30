---
url: /ko/mod/feishu/bot.md
---
# x feishu bot

Feishu 그룹 봇(webhook)을 사용하여 메시지 보내기

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x feishu bot send](#x-feishu-bot-send) | Feishu 그룹 봇(webhook)을 사용하여 메시지 보내기 |


### x feishu bot send

Feishu 그룹 봇(webhook)을 사용하여 메시지 보내기


- **예시**:

Webhook을 통해 Feishu로 텍스트 메시지 보내기

```sh
x feishu bot send --text "x-cmd 新版本发布成功"
```

제목이 "Demo of Feishu"인 메시지가 전송되며 "https://x-cmd.com/mod/feishu" 링크가 포함됩니다

```sh
x feishu bot send --richtext   \
  --title "Demo of Feishu" \
  --text "Welcome to x-cmd's website for details:" \
  --url "website" "https://x-cmd.com/mod/feishu"

```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x feishu bot send --raw](#x-feishu-bot-send-raw) | 원본 JSON 데이터 보내기 |
| [x feishu bot send --text](#x-feishu-bot-send-text) | 텍스트 메시지 보내기 |
| [x feishu bot send --richtext](#x-feishu-bot-send-richtext) | 텍스트, 이미지, 하이퍼링크로 구성된 리치 텍스트 메시지 보내기 |
| [x feishu bot send --image](#x-feishu-bot-send-image) | 이미지 메시지 보내기 |
| [x feishu bot send --share_chat](#x-feishu-bot-send-share-chat) | 그룹 명함 공유하기 |


### x feishu bot send --raw

원본 JSON 데이터 보내기


- **예시**:

텍스트 메시지를 Feishu 그룹에 보내기

```sh
x feishu send --raw - <<A
  {
      "msgtype": "text",
      "text": {
          "content": "<content>"
      }
  }
  A
```

파일에서 JSON 데이터를 읽고 메시지 보내기

```sh
cat markdown.json | x feishu send --raw -
```

- **사용법**:

```sh
x feishu bot send --raw <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 전송된 원본 JSON 메시지 내용. "-" 를 사용하면 표준 입력에서 JSON 데이터를 읽을 수 있습니다 |


### x feishu bot send --text

텍스트 메시지 보내기


- **예시**:

텍스트 메시지를 Feishu 그룹에 보내기

```sh
x feishu send --text "x-cmd 新版本发布成功"
```

- **사용법**:

```sh
x feishu bot send --text <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 메시지 내용 |


### x feishu bot send --richtext

텍스트, 이미지, 하이퍼링크로 구성된 리치 텍스트 메시지 보내기


- **예시**:

제목이 "Demo of Feishu"이고 "https://x-cmd.com/mod/feishu" 로 연결되는 메시지가 전송됩니다

```sh
x feishu send --richtext   \
  --title "Demo of Feishu" \
  --text "Welcome to x-cmd's website for details:" \
  --url "website" "https://x-cmd.com/mod/feishu"

```

- **사용법**:

```sh
x feishu bot send --richtext
```

### x feishu bot send --image

이미지 메시지 보내기


- **예시**:

로컬 이미지를 내 Feishu로 보내기

```sh
x feishu send --image --image_key "img_v2_41d7c836-04c1-4632-8ec6-4603707c098g"
```

- **사용법**:

```sh
x feishu bot send --image
```

### x feishu bot send --share_chat

그룹 명함 공유하기



::: tip
채팅 ID 획득 안내: https://open.feishu.cn/document/server-docs/group/chat/chat-id-description
:::


- **예시**:

그룹 명함을 내 Feishu로 보내기

```sh
x feishu send --share_chat --chat_id "oc_188b4521bd02781bef7928bf159d7f11"
```

- **사용법**:

```sh
x feishu bot send --share_chat
```