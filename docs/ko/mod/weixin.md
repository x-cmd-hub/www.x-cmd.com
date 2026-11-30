---
url: /ko/mod/weixin.md
---
# x weixin

x weixin을 사용하여 WeChat clawbot에 메시지를 보냅니다. 처음 사용할 때는 QR 코드 로그인 설정이 필요합니다.


::: tip
- 대화형 환경에서는 `x weixin login`으로 QR 코드로 로그인할 수 있습니다. 자격 증명은 로컬에 저장됩니다.
- `x weixin --cfg bot_token=<bot_token>`을 실행하여 봇 토큰을 직접 설정할 수도 있습니다.
:::


## 예시

QR 코드로 WeChat 봇에 로그인

```sh
x weixin login
```

메시지 수신 대기 시작

```sh
x weixin listen poll
```

WeChat 봇에 텍스트 메시지 보내기

```sh
x weixin send --text "Hello from WeChat bot"
```

WeChat 봇에 이미지 보내기

```sh
x weixin send --image /path/to/image.jpg
```

WeChat 봇에 파일 보내기

```sh
x weixin send --file /path/to/file.pdf
```

대화형 REPL 모드를 시작하여 수신한 메시지를 명령으로 실행하고 출력을 반환합니다

```sh
x weixin react --runner repl
```

최근 10개의 메시지 레코드 분석 (미디어 다운로드 및 복호화 포함)

```sh
x weixin parse 1:10
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x weixin bot](/ko/mod/weixin/bot.md) | WeChat 봇 기능 |
| [x weixin send](/ko/mod/weixin/send.md) | WeChat 봇에 메시지 보내기('x weixin bot send'의 축약형) |
| [x weixin login](/ko/mod/weixin/login.md) | QR 코드로 WeChat 봇에 로그인 |
| [x weixin listen](/ko/mod/weixin/listen.md) | WeChat 메시지 롱 폴링 |
| [x weixin parse](/ko/mod/weixin/parse.md) | WeChat 메시지를 분석하고 미디어 파일을 자동으로 다운로드 및 복호화 |
| [x weixin react](/ko/mod/weixin/react.md) | WeChat 메시지를 수신하며 지정된 모드에 따라 자동으로 응답 |
| [x weixin --cur](/ko/mod/weixin/--cur.md) | 현재 세션 기본값 관리 |
| [x weixin --cfg](/ko/mod/weixin/--cfg.md) | WeChat 설정 관리 |
