---
url: /ko/mod/feishu/react.md
---
# x feishu react

Feishu 메시지를 수신 대기하며 지정된 모드에 따라 자동 응답한다

## 예시

기본 모드(에코)로 시작하여 원본 메시지를 반환

```sh
x feishu react
```

대화형 REPL 모드를 시작하여 메시지를 명령으로 실행하고 출력을 반환

```sh
x feishu react --runner repl
```

통신이 정상적으로 동작하는지 확인하기 위한 간단한 에코 서비스를 시작

```sh
x feishu react --runner echo
```

## 사용법

```sh
x feishu react [OPTIONS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | 메시지 반응기 타임아웃 |
| `--runner` &lt;name&gt; |  | 반응기 실행 모드 |
