---
url: /ko/mod/telegram/cookbook-1.md
---

# x telegram - Telegram 그룹 봇으로 메시지 보내기

## 초기 설정: Bot Token 과 Chat ID 준비하기

Telegram 봇으로 메시지를 보내려면 먼저 Bot Token 과 Chat ID 를 얻어야 합니다. 다음 단계를 따르세요:

::::ol
:::li Telegram 봇 만들기
Telegram 에서 `BotFather` 를 검색해 안내에 따라 새 봇을 만드세요. 고유한 Bot Token 을 받게 됩니다
:::

:::li Chat ID 얻기
온라인 도구나 Telegram Bot API 를 사용해 대상 그룹이나 채널의 Chat ID 를 얻을 수 있습니다. Chat ID 는 대상 그룹이나 채널을 식별하는 숫자입니다
:::
::::

Bot Token 과 Chat ID 를 얻은 뒤에는 `init` 명령어나 `--cfg` 명령어로 초기 설정을 마칠 수 있습니다. `init` 명령어는 정보를 한 단계씩 입력하도록 안내해 줍니다.

```sh
x telegram init
```

**이미지 데모**

::: tip
--cfg 명령어로 Bot Token 과 Chat ID 를 바로 추가할 수도 있습니다
:::

`--cfg` 명령어로 Bot Token 과 Chat ID 를 바로 추가할 수도 있습니다:

```sh
x telegram --cfg token=<your_bot_token> chat=<your_chat_id>
```

## 간단한 텍스트 메시지 보내기

초기 설정을 마치면 간단한 텍스트 메시지를 보낼 수 있습니다:

```sh
x telegram send --text "x-cmd 새 버전이 성공적으로 출시되었습니다"
```

**이미지 데모**

## 이미지 메시지 보내기

이미지 메시지를 보내려면 이미지 파일 경로를 지정해야 합니다:

```sh
x telegram send --image --file_path ./image.jpg
```

**이미지 데모**

## 다른 종류의 메시지 보내기

`x telegram`은 영상, 음성, 문서 등 여러 종류의 메시지를 보낼 수 있습니다. 전체 명령어 목록과 파라미터 설명은 `x telegram --help` 를 참고하세요. 예를 들어 영상을 보내려면:

```sh
x telegram send --video --file_path ./video.mp4
```

## 다른 봇이나 그룹으로 메시지 보내기

`x telegram`은 여러 봇과 그룹의 설정을 관리할 수 있습니다.

### `--token` 과 `--chat_id` 파라미터 사용하기

다른 Bot Token 과 Chat ID 를 임시로 지정해 메시지를 보낼 수 있습니다:

```sh
x telegram send --text --token <your_bot_token> --chat <your_chat_id> "테스트 메시지"
```

**이미지 데모**

### 설정 프로파일 사용하기

`qywx` 와 비슷하게, 여러 봇과 그룹을 관리하는 설정 프로파일을 만들 수 있습니다.

먼저 `mybot` 이라는 이름의 프로파일을 만들고 Bot Token 과 Chat ID 를 이 프로파일에 저장합니다:

```sh
x telegram --cfg set --profile mybot token=<your_bot_token> chat=<your_chat_id>
```

그러면 `mybot` 프로파일로 메시지를 보낼 수 있습니다:

```sh
x telegram :mybot send --text "mybot 에서 보낸 테스트 메시지"
```

**이미지 데모**

::: warning
`<your_bot_token>` 과 `<your_chat_id>` 를 실제 Bot Token 과 Chat ID 로 바꿔 넣는 것을 잊지 마세요
:::
