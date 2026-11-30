---
url: /ko/mod/claw/telegram.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> telegram

Telegram 메시지 조회 도구

## 예시

시나리오: chatid mychatid 인 Telegram 채팅에 텍스트 메시지 보내기

```sh
x claw telegram send --chatid mychatid --text 'hello'
```

시나리오: chatid mychatid 의 100~200번째 줄 메시지를 일괄 검토

```sh
x claw telegram get-msg mychatid 100:200
```

시나리오: 100개의 메시지를 처리한 후 이 채팅 ID의 읽기 오프셋 갱신

```sh
x claw telegram update-offset mychatid 100
```

시나리오: 채팅 ID의 읽지 않은 수를 가져와 Agent를 시작할지 판단

```sh
x claw telegram unread-count mychatid
```

시나리오: 조건부 읽기 — 읽지 않은 메시지가 감지될 때만 메시지를 가져옵니다 (has-unread 는 종료 코드 0/1 사용)

```sh
if x claw telegram has-unread mychatid; then
    x claw telegram recent-msg mychatid
fi

```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x claw telegram get-msg](#x-claw-telegram-get-msg) | 줄 번호 범위로 메시지 가져오기 |
| [x claw telegram unread-count](#x-claw-telegram-unread-count) | 읽지 않은 메시지 수 표시 (숫자를 stdout으로 출력) |
| [x claw telegram recent-msg](#x-claw-telegram-recent-msg) | 최근 읽지 않은 메시지를 모두 표시 |
| [x claw telegram has-unread](#x-claw-telegram-has-unread) | 읽지 않은 메시지가 있는지 확인. 종료 코드 0은 있음, 1은 없음을 의미. stdout 출력 없음; 스크립트에서는 if 또는 &&/&#124;&#124; 로 종료 코드를 사용하세요. |
| [x claw telegram send](#x-claw-telegram-send) | 텍스트/이미지/파일/동영상 메시지를 보냅니다 |
| [x claw telegram update-offset](#x-claw-telegram-update-offset) | 읽기 오프셋을 지정한 줄 번호로 갱신하고 해당 줄까지의 메시지를 읽음으로 표시 |


### x claw telegram get-msg

줄 번호 범위로 메시지 가져오기


- **사용법**:

```sh
x claw telegram get-msg <#1> <#2> <#3>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Telegram 채팅 ID |
| `#2` | 줄 범위(예: 100:200) 또는 시작 줄 |
| `#3` | 끝 줄 번호(선택 사항, 시작 줄과 함께 사용) |


### x claw telegram unread-count

읽지 않은 메시지 수 표시 (숫자를 stdout으로 출력)


- **사용법**:

```sh
x claw telegram unread-count <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Telegram 채팅 ID |


### x claw telegram recent-msg

최근 읽지 않은 메시지를 모두 표시


- **사용법**:

```sh
x claw telegram recent-msg <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Telegram 채팅 ID |


### x claw telegram has-unread

읽지 않은 메시지가 있는지 확인. 종료 코드 0은 있음, 1은 없음을 의미. stdout 출력 없음; 스크립트에서는 if 또는 &&/&#124;&#124; 로 종료 코드를 사용하세요.


- **예시**:

시나리오: 폴링하고 읽지 않은 메시지가 있을 때만 읽어 빈 실행을 피함

```sh
if x claw telegram has-unread mychatid; then
    x claw telegram recent-msg mychatid
fi

```

- **사용법**:

```sh
x claw telegram has-unread <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Telegram 채팅 ID |


### x claw telegram send

텍스트/이미지/파일/동영상 메시지를 보냅니다


- **예시**:

지정한 채팅에 텍스트 메시지를 보냅니다

```sh
x claw telegram send --chatid <chatid> --text "Hello"
```

지정한 채팅에 이미지 메시지를 보냅니다

```sh
x claw telegram send --chatid <chatid> --image /path/to/image.png
```

지정한 채팅에 파일을 보냅니다

```sh
x claw telegram send --chatid <chatid> --file /path/to/file.pdf
```

지정한 채팅에 동영상 메시지를 보냅니다

```sh
x claw telegram send --chatid <chatid> --video /path/to/video.mp4
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x claw telegram send --text](#x-claw-telegram-send-text) | 지정한 채팅에 텍스트 메시지를 보냅니다 |
| [x claw telegram send --image](#x-claw-telegram-send-image) | 지정한 채팅에 이미지 메시지를 보냅니다 |
| [x claw telegram send --file](#x-claw-telegram-send-file) | 지정한 채팅에 파일을 보냅니다 |
| [x claw telegram send --video](#x-claw-telegram-send-video) | 지정한 채팅에 동영상 메시지를 보냅니다 |


### x claw telegram send --text

지정한 채팅에 텍스트 메시지를 보냅니다


- **예시**:

지정한 채팅에 텍스트 메시지를 보냅니다

```sh
x claw telegram send --chatid <chatid> --text "Hello"
```

- **사용법**:

```sh
x claw telegram send --text [OPTIONS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 텍스트 메시지 내용 |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Telegram 채팅 ID |


### x claw telegram send --image

지정한 채팅에 이미지 메시지를 보냅니다


- **예시**:

지정한 채팅에 이미지 메시지를 보냅니다

```sh
x claw telegram send --chatid <chatid> --image /path/to/image.png
```

- **사용법**:

```sh
x claw telegram send --image [OPTIONS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 이미지 파일 경로 |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Telegram 채팅 ID |


### x claw telegram send --file

지정한 채팅에 파일을 보냅니다


- **예시**:

지정한 채팅에 파일을 보냅니다

```sh
x claw telegram send --chatid <chatid> --file /path/to/file.pdf
```

- **사용법**:

```sh
x claw telegram send --file [OPTIONS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 파일 경로 |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Telegram 채팅 ID |


### x claw telegram send --video

지정한 채팅에 동영상 메시지를 보냅니다


- **예시**:

지정한 채팅에 동영상 메시지를 보냅니다

```sh
x claw telegram send --chatid <chatid> --video /path/to/video.mp4
```

- **사용법**:

```sh
x claw telegram send --video [OPTIONS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 동영상 파일 경로 |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Telegram 채팅 ID |


### x claw telegram update-offset

읽기 오프셋을 지정한 줄 번호로 갱신하고 해당 줄까지의 메시지를 읽음으로 표시


- **예시**:

시나리오: chatid 의 처음 100개 메시지를 읽음으로 표시하고 다음에는 101부터 시작

```sh
x claw telegram update-offset mychatid 100
```

- **사용법**:

```sh
x claw telegram update-offset <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Telegram 채팅 ID |
| `#2` | 오프셋을 갱신할 줄 번호 |
