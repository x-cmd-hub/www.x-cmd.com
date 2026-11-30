---
url: /ko/mod/feishu/cookbook-1.md
---

# x feishu - Feishu 그룹 봇으로 메시지 보내기

## 초기화 설정, Webhook URL 지정

Feishu 그룹 봇으로 메시지를 보내기 시작하려면 먼저 Webhook URL을 받아야 합니다. 아래 단계를 따라가세요.

::::ol
:::li 봇 추가
Feishu 그룹에서 오른쪽 위 모서리의 "..." 버튼을 클릭합니다
:::

:::li 봇 추가 선택
「봇 추가」를 선택합니다
:::

:::li 커스텀 봇 선택
「커스텀 봇」을 선택합니다
:::

:::li 생성하고 URL 받기
생성이 완료되면 봇 상세 페이지에서 webhook URL을 찾을 수 있습니다 (참고: `v3` 버전 봇을 선택하세요)
:::
::::

Webhook URL을 받으면 `init` 명령으로 지정한 자리에 webhook URL을 붙여 넣어 초기화 설정을 빠르게 끝낼 수 있습니다.

```sh
x feishu init
```

**image demo**

다음 명령을 실행하는 방법으로도 Webhook URL을 추가할 수 있습니다:

```sh
x feishu --cfg webhook=<webhook_URL>
```

## 단순 텍스트 메시지 보내기

초기화 설정을 마치면 메시지 종류와 내용만 지정해서 그룹 채팅으로 메시지를 보낼 수 있습니다.

```sh
x feishu send --text "x-cmd new version released successfully"
```

**image demo**

## 리치 텍스트 메시지 보내기

Feishu 봇은 텍스트, 이미지, 링크 등을 담은 리치 텍스트 메시지를 보낼 수 있습니다.

```sh
x feishu send --richtext \
   --title "Demo of feishu"  \
   --text "Welcome to x-cmd's website for details." \
   --url "website" "https://x-cmd.com/mod/feishu"
```

**image demo**

## 이미지 메시지 보내기

`image_key`를 통해 이미지 메시지를 보낼 수 있습니다. `image_key`는 Feishu의 이미지 업로드 인터페이스로 얻어야 합니다.

```sh
x feishu send --image --image_key <image_key>
```

**image demo**

## 그룹 공유 카드 메시지 보내기

Feishu 그룹에 그룹 카드를 공유할 수 있습니다.

```sh
x feishu send --share_chat --chat_id <chat_id>
```

**image demo**

## 다른 그룹 봇으로 메시지 보내기

`x feishu`는 필요에 따라 메시지를 보낼 그룹 봇을 고를 수 있습니다.

### `--webhook` 파라미터 사용

다른 그룹 봇의 Webhook URL을 잠시 사용하고 싶다면 `--webhook` 파라미터를 쓰면 됩니다.

```sh
x feishu send --text --webhook <webhook> "테스트"
```

**image demo**

### 설정 파일 프로파일 사용

그 밖에도 설정 파일을 통해 여러 그룹 봇을 관리할 수 있습니다.
먼저 `xbot`이라는 이름의 Profile을 만들고, 지정한 `<webhook>`를 이 Profile에 저장합니다:

```sh
x feishu --cfg set --profile xbot webhook=<webhook>
```

그러면 `xbot` Profile에 설정된 Webhook URL로 메시지를 보낼 수 있습니다:

```sh
# `:` 접두사로 사용할 Profile을 지정합니다
x feishu :xbot send --text "테스트"
```

**image demo**

이 방법을 쓰면 전역 설정을 바꾸지 않고 다른 봇으로 빠르게 전환할 수 있습니다.

::: warning
`/image/mod/feishu.*.webp` 는 모두 실제 이미지 경로와 파일명으로 바꿔야 한다는 점을 잊지 마세요.
:::
