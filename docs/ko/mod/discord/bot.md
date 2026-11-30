---
url: /ko/mod/discord/bot.md
---
# x discord bot

메시지 보내기

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x discord bot send](#x-discord-bot-send) | 메시지 보내기 |


### x discord bot send

메시지 보내기


- **예시**:

텍스트 메시지를 discord 로 전송하기

```sh
x discord bot send <content>
```

로컬 파일을 discord 로 업로드하기

```sh
x discord bot send file <file_path>
```

- **사용법**:

```sh
x discord bot send [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--raw` |  |
| `--text` | 텍스트 메시지 보내기 |
| `--file` | 로컬 파일 업로드하기 |
| `--card` | 카드 유형 메시지 보내기 |
