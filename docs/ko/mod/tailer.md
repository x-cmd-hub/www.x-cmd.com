---
url: /ko/mod/tailer.md
---
# x tailer

에이전트를 위한 메시지 큐 프레임워크.



다중 작성자 단일 독자 모드를 지원하며, A2A(에이전트 간) 메시지

통신에 사용됩니다.


::: tip run 으로 리스너를 시작하고 send 로 메시지를 보냅니다.
메시지 핸들러를 사용자 지정하려면 ___X_CMD_TAILER_HANDLE 환경 변수를 설정하세요.
:::


## 예시

예: 메시지 큐 리스너를 시작합니다

```sh
x tailer run /tmp/mq
```

예: 큐에 메시지를 보냅니다

```sh
x tailer send /tmp/mq "hello world"
```

예: GC 임계값을 20000개 메시지로 설정합니다

```sh
x tailer run --gc 20000 /tmp/mq
```

예: 대기 중인 메시지 수를 조회합니다

```sh
x tailer pending /tmp/mq
```

예: 구독 디렉터리에 mymq 큐를 구독합니다

```sh
x tailer sub /tmp/subscriptions mymq /tmp/mq
```

예: 일회성 구독, 게시 후 자동으로 해지됩니다

```sh
x tailer sub --once /tmp/subscriptions mymq /tmp/mq
```

예: mymq 구독 해지

```sh
x tailer unsub /tmp/subscriptions mymq
```

예: 모든 구독자에게 메시지를 게시합니다

```sh
x tailer pub /tmp/subscriptions
```

예: 일회성 구독자에게만 게시합니다

```sh
x tailer pub --once /tmp/subscriptions
```

예: 10000개 메시지로 처리량과 지연 시간을 테스트합니다

```sh
x tailer test --count 10000
```

예: 테스트를 위해 Docker 컨테이너에서 전송기 실행

```sh
x tailer test --docker 10000
```

예: bash:3 이미지와 sh 셸로 테스트합니다

```sh
x tailer test --docker --docker-image bash:3 --docker-shell sh 20000
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x tailer run](/ko/mod/tailer/run.md) | 메시지 큐 리스너를 시작하여 메시지를 계속 읽고 처리합니다 |
| [x tailer send](/ko/mod/tailer/send.md) | 큐에 메시지를 보내기 |
| [x tailer pending](/ko/mod/tailer/pending.md) | 큐의 대기 중인 메시지 수 조회 |
| [x tailer stop](/ko/mod/tailer/stop.md) | 실행 중인 메시지 큐 리스너를 중지합니다 |
| [x tailer sub](/ko/mod/tailer/sub.md) | 메시지 큐 구독하기 |
| [x tailer unsub](/ko/mod/tailer/unsub.md) | 메시지 큐 구독 해지 |
| [x tailer pub](/ko/mod/tailer/pub.md) | 모든 구독자에게 메시지를 게시합니다 |
| [x tailer test](/ko/mod/tailer/test.md) | tailer의 처리량 및 지연 시간 성능을 테스트합니다 |
| [x tailer sublist](/ko/mod/tailer/sublist.md) | 모든 구독자 나열 |
| [x tailer service](/ko/mod/tailer/service.md) | 게이트웨이 서비스 관리 |
