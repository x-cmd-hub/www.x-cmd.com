---
url: /ko/mod/qywx/react.md
---
# x qywx react

WXwork 메시지를 수신 대기하고 지정된 모드에 따라 자동으로 응답합니다

## 예시

기본 모드(echo)로 시작하여 원본 메시지를 반환합니다

```sh
x qywx react
```

대화형 REPL 모드를 시작하여 메시지를 명령으로 실행하고 출력을 반환합니다

```sh
x qywx react --runner repl
```

통신이 정상인지 확인하기 위한 간단한 에코 서비스를 시작합니다

```sh
x qywx react --runner echo
```

## 사용법

```sh
x qywx react [OPTIONS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | 메시지 리액터의 시간 초과 |
| `--runner` &lt;name&gt; |  | 리액터의 실행 모드 |
