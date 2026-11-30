---
url: /ko/mod/feishu.md
---
# x feishu

x feishu를 사용하여 Feishu 메시지를 보냅니다.


::: tip 웹훅 봇 (x feishu bot)
용도: 그룹에 보내는 단방향 알림. 예: CI/CD 빌드 알림(GitHub Actions), 서버 모니터링 경보

설정: https://x-cmd.com/mod/feishu/cookbook-1
:::

::: tip 스마트 봇 (x feishu abot)
용도: 백그라운드 리스너 서비스를 통해 메시지를 주고받습니다. 예: x claw와 연동하여 개인 AI 어시스턴트로 사용

최초 설정에는 app_id와 app_secret가 필요합니다 (Feishu 오픈 플랫폼에서 앱을 만들 때 얻음)

설정 명령: x feishu --cfg app_id=&lt;id&gt; app_secret=&lt;secret&gt;

설정 안내: https://open.feishu.cn/document/develop-an-echo-bot/introduction
:::

::: tip 리스닝 모드는 두 가지입니다:
1. --admin — 개인 채팅 모드(기본값)

   봇 생성자와 봇 사이의 개인 채팅을 수신합니다

   첫 실행 시 owner chat_id 설정이 필요합니다

   설정 명령: x feishu --cfg chatid=&lt;chat_id&gt;
2. --group — 그룹 채팅 모드

   chat_id 없음: 모든 그룹 목록을 자동으로 가져와 각 그룹을 수신합니다

   chat_id 있음: 지정한 그룹을 수신합니다
:::

::: tip
chat_id를 얻는 방법: 페이지 -&gt; 오른쪽 위 설정 -&gt; 아래에서 찾을 수 있습니다
:::

::: tip Feishu 스마트 봇을 claw와 연동하여 개인 AI 어시스턴트로 사용:
1. app_id, app_secret, owner chat_id 설정
2. Feishu 백그라운드 리스너 서비스 시작: x feishu abot service start
3. x claw를 시작하여 Feishu에 연결: x claw start --feishu
:::


## 예시

대화형 모드로 설정을 초기화

```sh
x feishu init
```

텍스트 유형 메시지를 Feishu 그룹에 보내기

```sh
x feishu send --text "x-cmd 新版本发布成功"
```

지능형 봇을 사용하여 텍스트 메시지 보내기

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

지능형 봇 리스너 서비스 시작(1:1 채팅 모드)

```sh
x feishu abot service start
```

그룹 채팅 모드로 시작하여 모든 그룹을 청취

```sh
x feishu abot service start --group
```

그룹 채팅 모드로 시작하여 지정된 그룹의 메시지를 청취

```sh
x feishu abot service start --group <chat_id>
```

리스너 서비스 중지(1:1 채팅 모드)

```sh
x feishu abot service stop
```

그룹 채팅 모드 리스너 서비스 중지

```sh
x feishu abot service stop --group
```

리스너 서비스를 재시작하기 (비공개 채팅 모드)

```sh
x feishu abot service restart
```

리스너 서비스 상태 확인(개인 채팅 모드)

```sh
x feishu abot service status
```

지정된 채팅의 서비스 로그 보기

```sh
x feishu abot service log <chat_id>
```

대화형 REPL 모드를 시작하여 메시지를 명령으로 실행하고 출력을 반환

```sh
x feishu react --runner repl
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x feishu send](/ko/mod/feishu/send.md) | Feishu 그룹 봇(webhook)을 사용하여 메시지 보내기 (`x feishu bot send`와 동일) |
| [x feishu bot](/ko/mod/feishu/bot.md) | Feishu 그룹 봇(webhook)을 사용하여 메시지 보내기 |
| [x feishu abot](/ko/mod/feishu/abot.md) | Feishu 지능형 봇을 사용하여 메시지를 보내고 리스너 서비스 관리하기 |
| [x feishu listen](/ko/mod/feishu/listen.md) | Feishu 메시지를 위한 롱 폴링 리스너 |
| [x feishu group](/ko/mod/feishu/group.md) | Feishu 그룹을 나열하고 그룹 정보와 멤버를 조회 |
| [x feishu parse](/ko/mod/feishu/parse.md) | Feishu 메시지를 파싱하고 미디어 파일을 자동으로 다운로드한다 |
| [x feishu react](/ko/mod/feishu/react.md) | Feishu 메시지를 수신 대기하며 지정된 모드에 따라 자동 응답한다 |
| [x feishu init](/ko/mod/feishu/init.md) | 대화형 모드를 사용하여 설정을 초기화 |
| [x feishu login](/ko/mod/feishu/login.md) | QR 코드를 스캔하여 Feishu 봇을 만들기 위한 로그인 |
| [x feishu --cur](/ko/mod/feishu/--cur.md) | 현재 세션 기본값 관리 |
| [x feishu --cfg](/ko/mod/feishu/--cfg.md) | Feishu 설정 관리 |
