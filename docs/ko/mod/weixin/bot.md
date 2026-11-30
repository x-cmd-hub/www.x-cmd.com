---
url: /ko/mod/weixin/bot.md
---
# x weixin bot

WeChat 봇 기능

## 예시

WeChat 봇에 텍스트 메시지 보내기

```sh
x weixin bot send --text "Hello from WeChat bot"
```

WeChat 봇에 이미지 보내기

```sh
x weixin bot send --image /path/to/image.jpg
```

WeChat 봇에 파일 보내기

```sh
x weixin bot send --file /path/to/file.pdf
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x weixin bot send](#x-weixin-bot-send) | WeChat 봇에 메시지 보내기 |
| [x weixin bot service](#x-weixin-bot-service) | 게이트웨이 서비스 관리 |
| [x weixin bot data](#x-weixin-bot-data) | WeChat 봇의 채팅 데이터 기록 가져오기 |


### x weixin bot send

WeChat 봇에 메시지 보내기


- **예시**:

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

- **사용법**:

```sh
x weixin bot send
```

### x weixin bot service

게이트웨이 서비스 관리


- **예시**:

예: 메시지 수신 대기 시작

```sh
x weixin service start
```

예: 게이트웨이 서비스 중지

```sh
x weixin service stop
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x weixin bot service start](#x-weixin-bot-service-start) | 게이트웨이 서비스 시작 |
| [x weixin bot service stop](#x-weixin-bot-service-stop) | 게이트웨이 서비스 중지 |
| [x weixin bot service restart](#x-weixin-bot-service-restart) | 게이트웨이 서비스 재시작 |
| [x weixin bot service status](#x-weixin-bot-service-status) | 게이트웨이 서비스 상태 표시 및 게이트웨이 점검 |
| [x weixin bot service log](#x-weixin-bot-service-log) | 게이트웨이 서비스 로그 표시 |


### x weixin bot service start

게이트웨이 서비스 시작


- **사용법**:

```sh
x weixin bot service start
```

### x weixin bot service stop

게이트웨이 서비스 중지


- **사용법**:

```sh
x weixin bot service stop
```

### x weixin bot service restart

게이트웨이 서비스 재시작


- **사용법**:

```sh
x weixin bot service restart
```

### x weixin bot service status

게이트웨이 서비스 상태 표시 및 게이트웨이 점검


- **사용법**:

```sh
x weixin bot service status
```

### x weixin bot service log

게이트웨이 서비스 로그 표시


- **사용법**:

```sh
x weixin bot service log
```

### x weixin bot data

WeChat 봇의 채팅 데이터 기록 가져오기


- **예시**:

데이터 파일 경로 표시

```sh
x weixin bot data which
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x weixin bot data which](#x-weixin-bot-data-which) | 데이터 파일 경로 표시 |


### x weixin bot data which

데이터 파일 경로 표시


- **사용법**:

```sh
x weixin bot data which
```