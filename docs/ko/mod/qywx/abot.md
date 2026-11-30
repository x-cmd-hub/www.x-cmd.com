---
url: /ko/mod/qywx/abot.md
---
# x qywx abot

WXwork 지능형 봇을 사용하여 메시지를 보내고 리스너 서비스를 관리합니다

## 예시

지능형 봇을 사용하여 텍스트 메시지 보내기

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

지능형 봇 리스너 서비스를 시작합니다

```sh
x qywx abot service start
```

지정된 대화의 데이터 파일 경로 표시

```sh
x qywx abot data which <chat_id>
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x qywx abot send](#x-qywx-abot-send) | WXwork 지능형 봇을 사용하여 메시지 보내기 |
| [x qywx abot service](#x-qywx-abot-service) | 지능형 봇 리스너 서비스 관리 |
| [x qywx abot data](#x-qywx-abot-data) | 지능형 봇 데이터 파일 관리 |


### x qywx abot send

WXwork 지능형 봇을 사용하여 메시지 보내기


- **예시**:

지정된 대화로 텍스트 메시지 보내기

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

지정된 대화로 이미지 메시지 보내기

```sh
x qywx abot send --image --chatid <chat_id> /path/to/image.png
```

지정된 대화로 파일 보내기

```sh
x qywx abot send --file --chatid <chat_id> /path/to/file.pdf
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x qywx abot send --text](#x-qywx-abot-send-text) | 텍스트 메시지 보내기 |
| [x qywx abot send --image](#x-qywx-abot-send-image) | 이미지 메시지 보내기 |
| [x qywx abot send --file](#x-qywx-abot-send-file) | 파일 보내기 |


### x qywx abot send --text

텍스트 메시지 보내기


- **사용법**:

```sh
x qywx abot send --text [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | 대화 ID |
| `--chat_type` 0&#124;1&#124;2 | 대화 유형. 1: 개인; 2: 그룹; 0 또는 비어 있음: 호환 |


### x qywx abot send --image

이미지 메시지 보내기


- **사용법**:

```sh
x qywx abot send --image [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | 대화 ID |
| `--chat_type` 0&#124;1&#124;2 | 대화 유형. 1: 개인; 2: 그룹; 0 또는 비어 있음: 호환 |


### x qywx abot send --file

파일 보내기


- **사용법**:

```sh
x qywx abot send --file [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | 대화 ID |
| `--chat_type` 0&#124;1&#124;2 | 대화 유형. 1: 개인; 2: 그룹; 0 또는 비어 있음: 호환 |


### x qywx abot service

지능형 봇 리스너 서비스 관리


- **예시**:

리스너 서비스를 시작합니다

```sh
x qywx abot service start
```

리스너 서비스를 중지합니다

```sh
x qywx abot service stop
```

서비스 상태 확인

```sh
x qywx abot service status
```

서비스 로그 보기

```sh
x qywx abot service log <chat_id>
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x qywx abot service start](#x-qywx-abot-service-start) | 지능형 봇 리스너 서비스를 시작합니다 |
| [x qywx abot service stop](#x-qywx-abot-service-stop) | 지능형 봇 리스너 서비스를 중지합니다 |
| [x qywx abot service restart](#x-qywx-abot-service-restart) | 지능형 봇 리스너 서비스를 재시작합니다 |
| [x qywx abot service status](#x-qywx-abot-service-status) | 지능형 봇 리스너 서비스 상태 표시 |
| [x qywx abot service log](#x-qywx-abot-service-log) | 지능형 봇 리스너 서비스 로그 표시 |


### x qywx abot service start

지능형 봇 리스너 서비스를 시작합니다


- **사용법**:

```sh
x qywx abot service start
```

### x qywx abot service stop

지능형 봇 리스너 서비스를 중지합니다


- **사용법**:

```sh
x qywx abot service stop
```

### x qywx abot service restart

지능형 봇 리스너 서비스를 재시작합니다


- **사용법**:

```sh
x qywx abot service restart
```

### x qywx abot service status

지능형 봇 리스너 서비스 상태 표시


- **사용법**:

```sh
x qywx abot service status
```

### x qywx abot service log

지능형 봇 리스너 서비스 로그 표시


- **사용법**:

```sh
x qywx abot service log
```

### x qywx abot data

지능형 봇 데이터 파일 관리


- **예시**:

지정된 대화의 데이터 파일 경로 표시

```sh
x qywx abot data which <chat_id>
```

- **사용법**:

```sh
x qywx abot data
```