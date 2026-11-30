---
url: /ko/mod/weixin/react.md
---
# x weixin react

WeChat 메시지를 수신하며 지정된 모드에 따라 자동으로 응답

## 예시

기본 모드(echo)로 시작하여 원본 메시지를 반환

```sh
x weixin react
```

대화형 REPL 모드를 시작하여 수신한 메시지를 명령으로 실행하고 출력을 반환합니다

```sh
x weixin react --runner repl
```

통신이 정상인지 확인하기 위한 간단한 에코 서비스를 시작

```sh
x weixin react --runner echo
```

## 사용법

```sh
x weixin react [OPTIONS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | 메시지 리액터 시간 초과 |
| `--runner` &lt;name&gt; |  | 리액터 실행 모드 |
