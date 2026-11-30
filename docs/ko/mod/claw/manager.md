---
url: /ko/mod/claw/manager.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> manager

x claw의 기본 하위 명령입니다. 코어 관리자와 대화하여 IM 플랫폼, 채팅 기록, 예약 작업을 관리합니다.


::: tip x claw 를 입력하면 이 모드로 들어갑니다.
대화형 모드에서는 복잡한 요구를 그대로 설명하세요. 예: "x-cmd의 GitHub 이슈를 추적하고 새로운 진행 상황이 있으면 알려줘".

단일 메시지 모드로는 한 문장으로 끝납니다. 예: x claw '오늘 Feishu 그룹의 중요한 메시지는 뭐야'.
:::


## 예시

최초 설정 — 한 문장으로 AI가 IM 플랫폼을 연결해줍니다

```sh
x claw
> "我刚装好，帮我连上微信和飞书群"

```

AI가 매일 뉴스를 감시하고 관련 콘텐츠를 보내도록 하세요

```sh
x claw
> "每天早上 8 点帮我扫一遍 Hacker News 和 GitHub Trending，有 AI 相关的推给我"

```

Vibe Coding: 개발 작업을 AI에 맡기고 완료 알림을 받으세요

```sh
x claw
> "帮我重构这个模块，不用等我，搞完通知我"
> "issue #123 那个功能，帮我实现一下，后台跑，搞完通知我"

```

크로스 플랫폼: 한 그룹을 요약해 다른 그룹에 전달

```sh
x claw
> "把飞书群今天的重要讨论整理成公告，发到企业微信和 Telegram"

```

빠른 작업: 한 문장으로 논의를 요약하고 액션 아이템을 추출

```sh
x claw '总结一下飞书群今天的讨论，把待办事项列出来'
```

## 사용법

```sh
x claw manager
```