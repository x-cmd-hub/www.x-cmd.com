---
url: /ko/mod/discord/send.md
---
# x discord send

메시지 보내기

## 예시

텍스트 메시지를 discord 로 전송하기

```sh
x discord send <content>
```

로컬 파일을 discord 로 업로드하기

```sh
x discord send file <file_path>
```

## 사용법

```sh
x discord send [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--text` |  | 텍스트 메시지 보내기 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--file` | 로컬 파일 보내기 |
| `--card` | 카드 유형 메시지 보내기 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x discord send --raw](#x-discord-send-raw) | 원본 JSON 보내기 |


### x discord send --raw

원본 JSON 보내기


- **예시**:

Markdown 메시지를 Discord 그룹에 보내기

```sh
x discord send --raw - <<A
  {
      "msgtype": "markdown",
      "markdown": {
          "content": ""
      }
  }
  A

```

파일에서 JSON 데이터를 읽고 메시지 보내기

```sh
cat markdown.json | x discord send --raw -
```

- **사용법**:

```sh
x discord send --raw [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 전송되는 원본 JSON 메시지 내용. "-" 를 사용하면 표준 입력에서 JSON 데이터를 읽을 수 있습니다 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--json`, `-j` | JSON 형식으로 출력 |
| `--webhook` | 메시지를 보내기 위해 지정된 봇 그룹이 사용하는 webhook |
