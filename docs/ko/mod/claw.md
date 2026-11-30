---
url: /ko/mod/claw.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span>

AI(Claude, Kimi, Codex 등)를 WeChat, Qywx, Feishu, Telegram에 연결합니다.

그룹 채팅에서 봇을 멘션하면 AI가 스스로 자료를 조사하고, 코드를 작성하고, 데이터를 처리한 뒤 결과를 다시 보냅니다.

그저 x claw 를 입력하면 AI 관리자와 대화하여 플랫폼 관리, 채팅 기록 열람, 예약 작업 설정을 할 수 있습니다.


::: tip x claw 를 입력하면 AI 관리자와 대화하여 IM 플랫폼 관리, 채팅 기록 열람, 예약 작업 설정을 할 수 있습니다.
x claw start 로 백그라운드 서비스를 시작한 뒤 x claw connect &lt;im&gt; 로 특정 플랫폼에 연결합니다.

x claw 'msg' 는 대화형 모드로 들어가지 않고도 단일 쿼리나 일회성 작업을 빠르게 수행합니다.
:::


## 예시

예: AI 관리자와 대화하기

```sh
x claw
```

예: claw 백그라운드 서비스 시작하기

```sh
x claw start
```

예: 서비스 시작 후 WeChat 연결하기

```sh
x claw connect weixin
```

예: 채팅 기록을 빠르게 조회해 요약하기

```sh
x claw '今天飞书群有什么重要消息'
```

예: 논의를 요약하고 실행 항목을 한 문장으로 추출하기

```sh
x claw '总结一下飞书群今天的讨论，把待办事项列出来'
```

예: 서비스를 시작하고 모든 Feishu 그룹에 연결하기

```sh
x claw start && x claw connect feishu:groups
```

예: 서비스, IM 연결, 예약 작업 상태 확인하기

```sh
x claw status
```

예: claw 서비스 로그 보기

```sh
x claw log
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x claw start](/ko/mod/claw/start.md) | x claw 백그라운드 서비스 시작 |
| [x claw stop](/ko/mod/claw/stop.md) | x claw 백그라운드 서비스를 중지하여 봇이 메시지를 수신하고 응답하지 않도록 합니다 |
| [x claw restart](/ko/mod/claw/restart.md) | x claw 백그라운드 서비스를 재시작하고 IM 플랫폼에 다시 연결하기 |
| [x claw service](/ko/mod/claw/service.md) | x claw 백그라운드 서비스 관리 |
| [x claw status](/ko/mod/claw/status.md) | 게이트웨이 서비스 상태 표시 |
| [x claw log](/ko/mod/claw/log.md) | 게이트웨이 서비스 로그 표시(시간순 정렬) |
| [x claw connect](/ko/mod/claw/connect.md) | 지정한 IM 플랫폼에 연결하고 메시지 수신 채널을 활성화합니다. 여러 플랫폼을 동시에 연결할 수 있습니다. |
| [x claw disconnect](/ko/mod/claw/disconnect.md) | 지정한 IM 플랫폼과의 연결을 끊고 메시지 수신을 중지합니다. 여러 플랫폼을 동시에 해제할 수 있습니다. |
| [x claw agentrequest](/ko/mod/claw/agentrequest.md) | AI 에이전트에 메시지 요청을 보내 지정된 작업을 수행시키고 해당 IM 세션에 결과를 회신합니다. |
| [x claw weixin](/ko/mod/claw/weixin.md) | WeChat 메시지 조회 도구 |
| [x claw telegram](/ko/mod/claw/telegram.md) | Telegram 메시지 조회 도구 |
| [x claw feishu](/ko/mod/claw/feishu.md) | Feishu 메시지 조회 도구 |
| [x claw cron](/ko/mod/claw/cron.md) | 예약 작업 관리(x cron 래퍼) |
| [x claw harness](/ko/mod/claw/harness.md) | claw가 사용하는 기본 에이전트 하네스를 표시하거나 전환한다(예: claude, codex, kimi-cli). |
| [x claw manager](/ko/mod/claw/manager.md) | x claw의 기본 하위 명령입니다. 코어 관리자와 대화하여 IM 플랫폼, 채팅 기록, 예약 작업을 관리합니다. |
| [x claw workspace](/ko/mod/claw/workspace.md) | 워크스페이스 템플릿을 수동으로 확인하고 업데이트한다 |
| [x claw init](/ko/mod/claw/init.md) | claw에 필요한 AI 에이전트 설정을 초기화합니다 (내부에서 x agent init 실행) |
| [x claw qywx](/ko/mod/claw/qywx.md) | Qywx(기업 위챗) 메시지 조회 도구 |
