---
url: /ko/mod/discord/cookbook-1.md
---

# x discord - Discord 그룹 봇으로 메시지 보내기

## 설정 초기화하고 Webhook URL 지정하기

Discord 그룹 봇으로 메시지를 보내려면 먼저 Webhook URL 을 받아야 합니다. 아래 단계를 따라주세요:

::::ol
:::li 채널 설정 들어가기
Discord 서버에서 메시지를 보내고 싶은 채널을 찾습니다
:::

:::li 설정 열기
채널 오른쪽 위 모서리의 톱니바퀴 아이콘(설정)을 클릭합니다
:::

:::li Webhook 만들기
왼쪽 메뉴에서 "Webhook" 을 선택 -> "Create Webhook" 를 클릭합니다
:::

:::li 설정하고 저장하기
Webhook 의 이름과 아바타를 정합니다(선택 사항). 그다음 "Create" 를 클릭하면 생성된 Webhook URL 을 볼 수 있습니다
:::
::::

Webhook URL 을 얻었다면 `init` 명령으로 지정된 위치에 webhook URL 을 붙여넣어 빠르게 초기화 설정을 마칠 수 있습니다.

```sh
x discord init
```

**discord 이미지 데모**

::: tip
다음 명령으로도 Webhook URL 을 추가할 수 있습니다
:::

다음 명령으로도 Webhook URL 을 추가할 수 있습니다:

```sh
x discord --cfg webhook=<webhook_URL>
```

## 단순 텍스트 메시지 보내기

초기화 설정을 마치면 메시지 내용을 지정해 Discord 채널에 쉽게 메시지를 보낼 수 있습니다.

```sh
x discord send --text "x-cmd 새 버전이 성공적으로 출시되었습니다!"
```

**discord 이미지 데모**

## 임베드 메시지(카드) 보내기

Discord 는 임베드 메시지(카드) 같은 더 풍부한 메시지 유형을 지원합니다. 제목, 설명, 이미지, 필드 같은 정보를 담을 수 있습니다.

```sh
x discord send --card \
  --username "x-cmd 봇" \
  --avatar_url "https://example.com/avatar.png" \
  --title "새 버전이 출시되었습니다!" \
  --description "x-cmd 새 버전 v1.0.0 이 성공적으로 출시되었습니다!" \
  --url "https://x-cmd.com" \
  --color 16711680  # 빨강
```

**discord 이미지 데모**

## 파일 보내기

`--file` 파라미터로 Discord 채널에 로컬 파일을 보낼 수 있습니다.

```sh
x discord send --file --file_path ./my_image.png
```

**discord 이미지 데모**

## 다른 그룹 봇으로 메시지 보내기

`x discord` 는 필요에 따라 다른 그룹 봇을 골라 메시지를 보낼 수 있습니다.

### `--webhook` 파라미터 사용하기

다른 그룹 봇의 Webhook URL 을 임시로 쓰고 싶다면 `--webhook` 파라미터를 쓰면 됩니다.

```sh
x discord send --text --webhook <webhook> "테스트"
```

**discord 이미지 데모**

### 설정 파일 Profile 사용하기

::: tip
설정 파일로 서로 다른 Discord 봇을 관리합니다
:::

설정 파일로 서로 다른 Discord 봇을 관리할 수도 있습니다.
먼저 `mybot` 이라는 이름의 Profile 을 만들고, 지정한 `<webhook>` 을 이 Profile 에 저장합니다:

```sh
x discord --cfg set --profile mybot webhook=<webhook>
```

그다음 `mybot` Profile 에 설정된 Webhook URL 로 메시지를 보낼 수 있습니다:

```sh
# `:` 접두사로 사용할 Profile 을 지정합니다
x discord :mybot send --text "테스트"
```

**discord 이미지 데모**

이 방법으로 전역 설정을 고치지 않고도 다른 봇으로 빠르게 전환할 수 있습니다.
