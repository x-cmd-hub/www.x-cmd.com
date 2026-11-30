---
url: /ko/mod/claw/qywx.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> qywx

Qywx(기업 위챗) 메시지 조회 도구

## 예시

시나리오: chatid mychatid 인 WeCom 채팅에 텍스트 메시지 보내기

```sh
x claw qywx send --chatid mychatid --text 'hello'
```

시나리오: chatid mychatid 의 100~200번째 줄 메시지를 일괄 검토

```sh
x claw qywx get-msg mychatid 100:200
```

시나리오: 100개의 메시지를 처리한 후 이 채팅 ID의 읽기 오프셋 갱신

```sh
x claw qywx update-offset mychatid 100
```

시나리오: 채팅 ID의 읽지 않은 수를 가져와 Agent를 시작할지 판단

```sh
x claw qywx unread-count mychatid
```

시나리오: 조건부 읽기 — 읽지 않은 메시지가 감지될 때만 메시지를 가져온다(has-unread 는 종료 코드 0/1 사용)

```sh
if x claw qywx has-unread mychatid; then
    x claw qywx recent-msg mychatid
fi

```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x claw qywx get-msg](#x-claw-qywx-get-msg) | 줄 번호 범위로 메시지 가져오기 |
| [x claw qywx unread-count](#x-claw-qywx-unread-count) | 읽지 않은 메시지 수 표시(숫자를 stdout으로 출력) |
| [x claw qywx recent-msg](#x-claw-qywx-recent-msg) | 최근 읽지 않은 메시지 모두 표시 |
| [x claw qywx has-unread](#x-claw-qywx-has-unread) | 읽지 않은 메시지가 있는지 확인한다. 종료 코드 0은 있음, 1은 없음을 뜻한다. stdout 출력은 없으며 스크립트에서 if 또는 &&/&#124;&#124; 로 종료 코드를 처리한다. |
| [x claw qywx send](#x-claw-qywx-send) | 텍스트/이미지/파일 메시지 보내기 |
| [x claw qywx update-offset](#x-claw-qywx-update-offset) | 읽기 오프셋을 지정한 줄 번호로 갱신하고 해당 줄까지의 메시지를 읽음으로 표시 |


### x claw qywx get-msg

줄 번호 범위로 메시지 가져오기


- **사용법**:

```sh
x claw qywx get-msg <#1> <#2> <#3>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | WeCom chatid |
| `#2` | 줄 범위(예: 100:200) 또는 시작 줄 |
| `#3` | 끝 줄 번호(선택, 시작 줄과 함께 사용) |


### x claw qywx unread-count

읽지 않은 메시지 수 표시(숫자를 stdout으로 출력)


- **사용법**:

```sh
x claw qywx unread-count <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | WeCom chatid |


### x claw qywx recent-msg

최근 읽지 않은 메시지 모두 표시


- **사용법**:

```sh
x claw qywx recent-msg <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | WeCom chatid |


### x claw qywx has-unread

읽지 않은 메시지가 있는지 확인한다. 종료 코드 0은 있음, 1은 없음을 뜻한다. stdout 출력은 없으며 스크립트에서 if 또는 &&/&#124;&#124; 로 종료 코드를 처리한다.


- **예시**:

시나리오: 읽지 않은 메시지가 있을 때만 폴링하고 읽어 빈 실행을 피한다

```sh
if x claw qywx has-unread mychatid; then
    x claw qywx recent-msg mychatid
fi

```

- **사용법**:

```sh
x claw qywx has-unread <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | WeCom chatid |


### x claw qywx send

텍스트/이미지/파일 메시지 보내기


- **예시**:

지정된 채팅에 텍스트 메시지 보내기

```sh
x claw qywx send --chatid <chatid> --text "Hello"
```

지정된 채팅에 이미지 메시지 보내기

```sh
x claw qywx send --chatid <chatid> --image /path/to/image.png
```

지정된 채팅에 파일 보내기

```sh
x claw qywx send --chatid <chatid> --file /path/to/file.pdf
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x claw qywx send --text](#x-claw-qywx-send-text) | 지정된 채팅에 텍스트 메시지 보내기 |
| [x claw qywx send --image](#x-claw-qywx-send-image) | 지정된 채팅에 이미지 메시지 보내기 |
| [x claw qywx send --file](#x-claw-qywx-send-file) | 지정된 채팅에 파일 보내기 |


### x claw qywx send --text

지정된 채팅에 텍스트 메시지 보내기


- **예시**:

지정된 채팅에 텍스트 메시지 보내기

```sh
x claw qywx send --chatid <chatid> --text "Hello"
```

- **사용법**:

```sh
x claw qywx send --text [OPTIONS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 텍스트 메시지 내용 |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | WeCom chatid |


### x claw qywx send --image

지정된 채팅에 이미지 메시지 보내기


- **예시**:

지정된 채팅에 이미지 메시지 보내기

```sh
x claw qywx send --chatid <chatid> --image /path/to/image.png
```

- **사용법**:

```sh
x claw qywx send --image [OPTIONS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 이미지 파일 경로 |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | WeCom chatid |


### x claw qywx send --file

지정된 채팅에 파일 보내기


- **예시**:

지정된 채팅에 파일 보내기

```sh
x claw qywx send --chatid <chatid> --file /path/to/file.pdf
```

- **사용법**:

```sh
x claw qywx send --file [OPTIONS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 파일 경로 |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | WeCom chatid |


### x claw qywx update-offset

읽기 오프셋을 지정한 줄 번호로 갱신하고 해당 줄까지의 메시지를 읽음으로 표시


- **예시**:

시나리오: 채팅 ID의 처음 100개 메시지를 읽음으로 표시하고 다음에는 101부터 시작

```sh
x claw qywx update-offset mychatid 100
```

- **사용법**:

```sh
x claw qywx update-offset <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | WeCom chatid |
| `#2` | 오프셋을 갱신할 줄 번호 |
