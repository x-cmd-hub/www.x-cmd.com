---
url: /ko/mod/dingtalk/cookbook-1.md
---

# x dingtalk - DingTalk 그룹 봇으로 메시지 보내기

## 설정 초기화하고 Webhook URL 지정하기

DingTalk 그룹 봇으로 메시지를 보내려면 먼저 Webhook URL 을 받아야 합니다. 아래 단계를 따라주세요:

::::ul
:::li 봇 추가하기
DingTalk 그룹에서 오른쪽 위 모서리의 "..." 버튼을 클릭합니다
:::

:::li 스마트 그룹 어시스턴트 선택하기
"Smart Group Assistant" -> "Add Bot" 을 선택합니다
:::

:::li 사용자 정의 봇 만들기
"Custom Bot" 을 선택하고 안내에 따라 생성을 마칩니다. 생성이 끝나면 봇 상세 페이지에서 webhook URL 을 찾을 수 있습니다
:::
::::

Webhook URL 을 얻었다면 `init` 명령으로 지정된 위치에 webhook URL 을 붙여넣어 빠르게 초기화 설정을 마칠 수 있습니다.

```sh
x dingtalk init
```

**이미지 데모**

다음 명령으로도 Webhook URL 을 추가할 수 있습니다:

```sh
x dingtalk --cfg webhook=<webhook_URL>
```

## 단순 텍스트 메시지 보내기

초기화 설정을 마치면 메시지 종류와 내용을 지정해 그룹 채팅에 쉽게 메시지를 보낼 수 있습니다.

```sh
x dingtalk send --text "x-cmd 새 버전이 성공적으로 출시되었습니다"
```

**이미지 데모**

## Markdown 메시지 보내기

더 정돈된 형식으로 메시지를 보내고 싶다면 Markdown 형식을 쓸 수 있습니다.

```sh
x dingtalk send --markdown --title "x-cmd 새 버전 출시" "## ✅ x-cmd new version v1.0.0 released successfully <at>all</at>\nUsers who have installed **x-cmd**, quickly use `x upgrade` to upgrade!\n>Website: [https://x-cmd.com](https://x-cmd.com)\n>Github: [github.com/x-cmd/x-cmd](https://github.com/x-cmd/x-cmd)"
```

::: warning
주의: DingTalk 의 Markdown 문법은 다른 플랫폼과 조금 다를 수 있습니다. `@all` 은 `<at>all</at>` 같은 문법을 써야 합니다.
:::

**이미지 데모**

## 링크 메시지 보내기

DingTalk 은 링크 메시지도 지원해서, 관련 자료로 빠르게 이동하기 편리합니다.

```sh
x dingtalk send --link \
  --title "x-cmd 공식 웹사이트" \
  --url "https://x-cmd.com" \
  --picurl "https://codeberg.org/curry798/tea/raw/branch/main/og.png" \
  --text "x-cmd 공식 웹사이트에 오신 것을 환영합니다!"
```

**이미지 데모**

## 리치 텍스트 메시지 보내기 (ActionCard)

DingTalk 의 리치 텍스트 메시지는 보통 ActionCard 형태로 표현되며, 버튼 같은 인터랙티브 요소를 포함할 수 있습니다.

```sh
x dingtalk send --sing_action \
  --title "x-cmd 새 버전 출시" \
  --text "x-cmd 새 버전이 나왔습니다, 지금 업그레이드하세요!" \
  --btn "자세히 보기" "https://x-cmd.com"
```

::: tip
이것은 버튼 하나로 된 ActionCard 예시입니다. `--multi_action` 을 쓰면 여러 버튼이 있는 ActionCard 도 보낼 수 있습니다.
:::

**이미지 데모**

## 다른 그룹 봇으로 메시지 보내기

`x dingtalk` 은 `x qywx` 와 비슷하게 다른 그룹 봇으로 메시지를 보내는 것도 지원합니다. `--webhook` 파라미터로 웹훅 URL 을 임시로 지정할 수도 있고, 설정 파일로 여러 봇을 관리할 수도 있습니다. (설정 파일 부분은 qywx 와 같으니 qywx 장을 참고하세요.)

위 단계를 거치면 `x dingtalk` 로 DingTalk 그룹에 여러 종류의 메시지를 쉽게 보낼 수 있습니다. 예시 이미지 경로는 실제로 유효한 이미지 링크로 바꾸는 것을 잊지 마세요.
