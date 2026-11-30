---
url: /ko/mod/qywx/cookbook-1.md
---

# x qywx - 그룹 봇으로 메시지 보내기

## 초기 설정: Webhook URL 지정하기

그룹 봇으로 메시지를 보내기 시작하려면 먼저 Webhook URL을 받아야 합니다. 아래 단계를 따라가세요:

::::ul
:::li 봇 추가
WeCom 그룹 채팅에서 오른쪽 위 모서리의 "..." 버튼을 클릭합니다
:::

:::li 그룹 봇 추가 선택
"Add Group Bot"을 선택합니다
:::

:::li Webhook URL 받기
생성에 성공하면 봇 상세 페이지에서 webhook URL을 찾을 수 있습니다
:::
::::

Webhook URL을 받은 뒤 `init` 명령으로 지정한 자리에 webhook URL을 붙여 넣어 초기 설정을 빠르게 끝낼 수 있습니다.

```sh
x qywx init
```

![x qywx init](/ko/image/mod/qywx.init.webp)

::: tip
다음 명령을 실행하는 방법으로도 Webhook URL을 추가할 수 있습니다
:::

또는 다음을 실행해도 됩니다:

```sh
x qywx --cfg webhook=<webhook_URL>
```

## 단순 텍스트 메시지 보내기

초기 설정을 마치면 메시지 종류와 내용만 지정해서 그룹 채팅으로 메시지를 보낼 수 있습니다.

```sh
x qywx send --text "x-cmd 새 버전이 성공적으로 출시되었습니다"
```

![x qywx send --text](/ko/image/mod/qywx.1_1.webp)
![text](/ko/image/mod/qywx.1_2.webp)

## Markdown 메시지 보내기

더 정형화된 형태로 메시지를 보내고 싶다면 Markdown 형식을 쓸 수 있습니다.

```sh
x qywx send --markdown '## ✅  x-cmd new version v1.0.0 released successfully <@all>
Users who have installed **x-cmd**, quickly upgrade using `x upgrade`!
>Website: [https://x-cmd.com](https://x-cmd.com)
>Github: [github.com/x-cmd/x-cmd](https://github.com/x-cmd/x-cmd)'
```

![x qywx send --markdown](/ko/image/mod/qywx.2_1.webp)
![markdown](/ko/image/mod/qywx.2_2.webp)

## 리치 텍스트 메시지 보내기

이미지와 링크를 포함한 리치 텍스트 메시지를 보내고 싶다면 다음 명령을 쓰세요:

```sh
x qywx send --richtext \
   --title "qywx 데모"  \
   --url "https://x-cmd.com/mod/qywx" \
   --picurl "https://codeberg.org/curry798/tea/raw/branch/main/og.png" \
   --description "자세한 내용은 x-cmd 웹사이트에서 확인하세요."
```

![x qywx send --richtext](/ko/image/mod/qywx.3_1.webp)
![richtext](/ko/image/mod/qywx.3_2.webp)

## 다른 그룹 봇으로 메시지 보내기

`x qywx`는 필요에 따라 다른 그룹 봇으로 메시지를 보낼 수 있습니다.

### `--webhook` 파라미터 사용하기

다른 그룹 봇의 Webhook URL을 잠시 사용하고 싶다면 `--webhook` 파라미터를 쓰면 됩니다.

```sh
x qywx send --text --webhook <webhook> "테스트"
```

![x qywx send --webhook](/ko/image/mod/qywx.4_1.webp)

### 설정 프로파일 사용하기

그 밖에도 설정 프로파일을 통해 여러 그룹 봇을 관리할 수 있습니다.
먼저 xbot이라는 이름의 Profile을 만들고, 지정한 `<webhook>`를 이 Profile에 저장합니다:

```sh
x qywx --cfg set --profile xbot webhook=<webhook>
```

그러면 `xbot` Profile에 설정된 Webhook URL로 메시지를 보낼 수 있습니다:

```sh
# `:` 접두사는 사용할 Profile을 지정합니다
x qywx :xbot send --text "테스트"
```

![x qywx :xbot](/ko/image/mod/qywx.5_1.webp)
![xbot](/ko/image/mod/qywx.5_2.webp)

이렇게 하면 전역 설정을 바꾸지 않고 다른 봇으로 빠르게 전환할 수 있습니다.
