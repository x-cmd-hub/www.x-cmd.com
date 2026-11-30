---
url: /ko/mod/telegram/send.md
---
# x telegram send

Telegram 그룹 봇을 사용하여 메시지 전송(`x telegram bot send`와 동일)

## 예시

텍스트 메시지를 Telegram 그룹에 전송

```sh
x telegram send --text "x-cmd v1.0 released successfully"
```

텍스트 메시지를 Telegram 채널에 전송

```sh
x telegram send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

텍스트 메시지를 보내고 데이터 파일에 저장

```sh
x telegram send --text --chatid "-967810017" --fp "x-cmd v1.0 released successfully"
```

a.png 이미지를 Telegram 그룹에 전송

```sh
x telegram send --image --chatid "-967810017" --file_path ./a.png
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x telegram send --text](#x-telegram-send-text) | 텍스트 메시지 전송 |
| [x telegram send --raw](#x-telegram-send-raw) | 원본 JSON 전송 |
| [x telegram send --contact](#x-telegram-send-contact) | 전화 연락처 전송 |
| [x telegram send --dice](#x-telegram-send-dice) | 무작위 값을 표시하는 애니메이션 이모지 전송 |
| [x telegram send --location](#x-telegram-send-location) | 위치 전송 |
| [x telegram send --venue](#x-telegram-send-venue) | 장소 설명이 포함된 지도 위치를 전송 |
| [x telegram send --poll](#x-telegram-send-poll) | 설문 메시지 전송 |
| [x telegram send --stop_poll](#x-telegram-send-stop-poll) | 설문 중지 |
| [x telegram send --image](#x-telegram-send-image) | 이미지 메시지 전송 |
| [x telegram send --file](#x-telegram-send-file) | 일반 파일 메시지 전송 |
| [x telegram send --video_note](#x-telegram-send-video-note) | 비디오 노트 메시지 전송 |
| [x telegram send --video](#x-telegram-send-video) | 동영상 메시지 전송 |
| [x telegram send --audio](#x-telegram-send-audio) | 오디오 메시지 전송 |
| [x telegram send --voice](#x-telegram-send-voice) | 음성 메시지 전송 |
| [x telegram send --animation](#x-telegram-send-animation) | 애니메이션 메시지 전송(GIF 또는 무음 H.264/MPEG-4 AVC 비디오) |


### x telegram send --text

텍스트 메시지 전송


- **예시**:

텍스트 메시지를 Telegram 그룹에 전송

```sh
x telegram send --text "x-cmd v1.0 released successfully"
```

텍스트 메시지를 Telegram 그룹에 전송

```sh
x telegram send --text --chatid "-967810017" "x-cmd v1.0 released successfully"
```

텍스트 메시지를 Telegram 채널에 전송

```sh
x telegram send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

텍스트 메시지를 보내고 데이터 파일에 저장

```sh
x telegram send --text --chatid "-967810017" --fp "x-cmd v1.0 released successfully"
```

- **사용법**:

```sh
x telegram send --text [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Markdown 텍스트 메시지 내용 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--chatid` | 대상 채팅의 고유 식별자 또는 대상 채널의 사용자 이름(@channelusername 형식) |
| `--pipe`, `-p` | 파이프 내용을 가져오도록 지정 |
| `--token` | 지정된 그룹 봇이 메시지 전송에 사용하는 토큰 |
| `--fp` | 보낸 메시지 내용을 데이터 파일에 기록 |


### x telegram send --raw

원본 JSON 전송


- **예시**:

텍스트 메시지를 Telegram 그룹에 전송

```sh
x telegram send raw - <<A
  {
      "chat_id": "-790401234",
      "text": "hello"
  }
  A
```

- **사용법**:

```sh
x telegram send --raw [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 전송된 원본 JSON 메시지 내용. "-"를 사용하면 표준 입력에서 JSON 데이터를 읽을 수 있습니다 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--msg_type` | 메시지 유형 제공 |
| `--token` | 지정된 그룹 봇이 메시지 전송에 사용하는 토큰 |


### x telegram send --contact

전화 연락처 전송


- **예시**:

전화 연락처를 Telegram 그룹에 전송

```sh
x telegram send --contact --chatid "-967810017" --phone_number "123456789" --first_name "x-cmd"
```

- **사용법**:

```sh
x telegram send --contact [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--phone_number` | 연락처의 전화번호 |
| `--first_name` | 연락처의 이름 |
| `--chatid` | 대상 채팅의 고유 식별자 또는 대상 채널의 사용자 이름(@channelusername 형식) |
| `--token` | 지정된 그룹 봇이 메시지 전송에 사용하는 토큰 |
| `--fp` | 보낸 메시지 내용을 데이터 파일에 기록 |


### x telegram send --dice

무작위 값을 표시하는 애니메이션 이모지 전송


- **예시**:

무작위 값을 표시하는 애니메이션 이모지 전송

```sh
x telegram send --dice --chatid "-967810017"
```

- **사용법**:

```sh
x telegram send --dice [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--chatid` | 대상 채팅의 고유 식별자 또는 대상 채널의 사용자 이름(@channelusername 형식) |
| `--token` | 지정된 그룹 봇이 메시지 전송에 사용하는 토큰 |


### x telegram send --location

위치 전송


- **예시**:

위도 52, 경도 53인 지도 위치를 Telegram 그룹에 전송

```sh
x telegram send --location --chatid "-967810017" --latitude "52" --longitude "53"
```

- **사용법**:

```sh
x telegram send --location [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--latitude` | 해당 위치의 위도 |
| `--longitude` | 해당 위치의 경도 |
| `--chatid` | 대상 채팅의 고유 식별자 또는 대상 채널의 사용자 이름(@channelusername 형식) |
| `--token` | 지정된 그룹 봇이 메시지 전송에 사용하는 토큰 |
| `--fp` | 보낸 메시지 내용을 데이터 파일에 기록 |


### x telegram send --venue

장소 설명이 포함된 지도 위치를 전송


- **예시**:

장소 설명이 포함된 위치를 Telegram 그룹에 전송

```sh
x telegram send --venue --chatid "-967810017" --title "Starbucks" --address "123 Main Street" --latitude "52" --longitude "53"
```

- **사용법**:

```sh
x telegram send --venue [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--title` | 해당 장소의 이름 |
| `--address` | 해당 장소의 주소 |
| `--latitude` | 해당 위치의 위도 |
| `--longitude` | 해당 위치의 경도 |
| `--chatid` | 대상 채팅의 고유 식별자 또는 대상 채널의 사용자 이름(@channelusername 형식) |
| `--token` | 지정된 그룹 봇이 메시지 전송에 사용하는 토큰 |


### x telegram send --poll

설문 메시지 전송


- **예시**:

설문을 Telegram 그룹에 전송

```sh
x telegram send --poll --chatid "-967810017" --question "A Test" --options test1,test2
```

- **사용법**:

```sh
x telegram send --poll [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--question` | 설문 질문(1-300자) |
| `--options` | 2~10개의 답변 옵션 목록 |
| `--chatid` | 대상 채팅의 고유 식별자 또는 대상 채널의 사용자 이름(@channelusername 형식) |
| `--token` | 지정된 그룹 봇이 메시지 전송에 사용하는 토큰 |
| `--fp` | 보낸 메시지 내용을 데이터 파일에 기록 |


### x telegram send --stop_poll

설문 중지


- **사용법**:

```sh
x telegram send --stop_poll [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--message_id` | 설문이 포함된 원본 메시지의 식별자 |
| `--chatid` | 대상 채팅의 고유 식별자 또는 대상 채널의 사용자 이름(@channelusername 형식) |
| `--token` | 지정된 그룹 봇이 메시지 전송에 사용하는 토큰 |


### x telegram send --image

이미지 메시지 전송


- **예시**:

a.png 이미지를 Telegram 그룹에 전송

```sh
x telegram send --image --chatid "-967810017" --file_path ./a.png
```

- **사용법**:

```sh
x telegram send --image [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--file_path` | 파일 경로 |
| `--chatid` | 대상 채팅의 고유 식별자 또는 대상 채널의 사용자 이름(@channelusername 형식) |
| `--token` | 지정된 그룹 봇이 메시지 전송에 사용하는 토큰 |
| `--fp` | 파일의 로컬 사본을 저장하고 경로를 데이터 파일에 기록 |


### x telegram send --file

일반 파일 메시지 전송


- **예시**:

a.txt 파일을 Telegram 그룹에 전송

```sh
x telegram send --file --chatid "-967810017" --file_path ./a.txt
```

파일을 보내고 데이터 파일에 저장

```sh
x telegram send --file --chatid "-967810017" --fp --file_path ./a.txt
```

- **사용법**:

```sh
x telegram send --file [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--file_path` | 파일 경로 |
| `--chatid` | 대상 채팅의 고유 식별자 또는 대상 채널의 사용자 이름(@channelusername 형식) |
| `--token` | 지정된 그룹 봇이 메시지 전송에 사용하는 토큰 |
| `--fp` | 파일의 로컬 사본을 저장하고 경로를 데이터 파일에 기록 |


### x telegram send --video_note

비디오 노트 메시지 전송


- **예시**:

a.mp4 비디오 노트를 Telegram 그룹에 전송

```sh
x telegram send --video_note --chatid "-967810017" --file_path ./a.mp4
```

비디오 노트를 보내고 데이터 파일에 저장

```sh
x telegram send --video_note --chatid "-967810017" --fp --file_path ./a.mp4
```

- **사용법**:

```sh
x telegram send --video_note [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--file_path` | 파일 경로 |
| `--chatid` | 대상 채팅의 고유 식별자 또는 대상 채널의 사용자 이름(@channelusername 형식) |
| `--token` | 지정된 그룹 봇이 메시지 전송에 사용하는 토큰 |
| `--fp` | 파일의 로컬 사본을 저장하고 경로를 데이터 파일에 기록 |


### x telegram send --video

동영상 메시지 전송


- **예시**:

a.mp4 동영상을 Telegram 그룹에 전송

```sh
x telegram send --video --chatid "-967810017" --file_path ./a.mp4
```

동영상을 보내고 데이터 파일에 저장

```sh
x telegram send --video --chatid "-967810017" --fp --file_path ./a.mp4
```

- **사용법**:

```sh
x telegram send --video [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--file_path` | 파일 경로 |
| `--chatid` | 대상 채팅의 고유 식별자 또는 대상 채널의 사용자 이름(@channelusername 형식) |
| `--token` | 지정된 그룹 봇이 메시지 전송에 사용하는 토큰 |
| `--fp` | 파일의 로컬 사본을 저장하고 경로를 데이터 파일에 기록 |


### x telegram send --audio

오디오 메시지 전송


- **예시**:

a.mp4 오디오를 Telegram 그룹에 전송

```sh
x telegram send --audio --chatid "-967810017" --file_path ./a.mp4
```

오디오를 보내고 데이터 파일에 저장

```sh
x telegram send --audio --chatid "-967810017" --fp --file_path ./a.mp4
```

- **사용법**:

```sh
x telegram send --audio [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--file_path` | 파일 경로 |
| `--chatid` | 대상 채팅의 고유 식별자 또는 대상 채널의 사용자 이름(@channelusername 형식) |
| `--token` | 지정된 그룹 봇이 메시지 전송에 사용하는 토큰 |
| `--fp` | 파일의 로컬 사본을 저장하고 경로를 데이터 파일에 기록 |


### x telegram send --voice

음성 메시지 전송


- **예시**:

a.mp4 음성 메시지를 Telegram 그룹에 전송

```sh
x telegram send voice --chatid "-967810017" --file_path ./a.mp4
```

음성 메시지를 보내고 데이터 파일에 저장

```sh
x telegram send --voice --chatid "-967810017" --fp --file_path ./a.mp4
```

- **사용법**:

```sh
x telegram send --voice [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--file_path` | 파일 경로 |
| `--chatid` | 대상 채팅의 고유 식별자 또는 대상 채널의 사용자 이름(@channelusername 형식) |
| `--token` | 지정된 그룹 봇이 메시지 전송에 사용하는 토큰 |
| `--fp` | 파일의 로컬 사본을 저장하고 경로를 데이터 파일에 기록 |


### x telegram send --animation

애니메이션 메시지 전송(GIF 또는 무음 H.264/MPEG-4 AVC 비디오)


- **예시**:

a.gif 애니메이션 파일을 Telegram 그룹에 전송

```sh
x telegram send --animation --chatid "-967810017" --file_path ./a.gif
```

애니메이션을 보내고 데이터 파일에 저장

```sh
x telegram send --animation --chatid "-967810017" --fp --file_path ./a.gif
```

- **사용법**:

```sh
x telegram send --animation [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--file_path` | 파일 경로 |
| `--chatid` | 대상 채팅의 고유 식별자 또는 대상 채널의 사용자 이름(@channelusername 형식) |
| `--token` | 지정된 그룹 봇이 메시지 전송에 사용하는 토큰 |
| `--fp` | 파일의 로컬 사본을 저장하고 경로를 데이터 파일에 기록 |
