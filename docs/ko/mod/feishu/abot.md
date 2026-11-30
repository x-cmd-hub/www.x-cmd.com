---
url: /ko/mod/feishu/abot.md
---
# x feishu abot

Feishu 지능형 봇을 사용하여 메시지를 보내고 리스너 서비스 관리하기

## 예시

지능형 봇을 사용하여 텍스트 메시지 보내기

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

지능형 봇을 사용하여 지정된 메시지에 답장하기

```sh
x feishu abot reply --msgid <message_id> "Hello"
```

지정된 메시지에 이모지 반응 추가

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

지정된 메시지에서 이모지 반응을 제거한다

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

지능형 봇 리스너 서비스를 시작합니다

```sh
x feishu abot service start
```

지정된 채팅의 데이터 파일 경로 표시하기

```sh
x feishu abot data which <chat_id>
```

현재 앱의 기본 정보 조회

```sh
x feishu abot info
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x feishu abot info](#x-feishu-abot-info) | Feishu 앱의 기본 정보 조회 |
| [x feishu abot send](#x-feishu-abot-send) | Feishu 지능형 봇을 사용하여 메시지 보내기 |
| [x feishu abot reply](#x-feishu-abot-reply) | Feishu 지능형 봇을 사용하여 지정된 메시지에 답장하기 |
| [x feishu abot reaction](#x-feishu-abot-reaction) | 메시지의 이모지 반응을 관리한다 |
| [x feishu abot service](#x-feishu-abot-service) | 스마트 봇의 리스너 서비스를 관리한다 |
| [x feishu abot data](#x-feishu-abot-data) | 스마트 봇의 데이터 파일을 관리한다 |


### x feishu abot info

Feishu 앱의 기본 정보 조회



::: tip app_id는 Feishu 앱의 고유 식별자(형식: cli_xxxxx)이며, Feishu 오픈 플랫폼에서 앱을 만들 때 얻습니다
--appid를 생략하면 me를 사용하며, 이는 현재 설정된 앱을 조회하는 것과 같습니다

다른 앱을 조회하려면 "Get app info" 범위(admin:app.info:readonly)가 필요합니다
:::

::: tip open_id(기본값) — 현재 앱 내의 사용자를 식별합니다. 동일한 사용자라도 앱마다 open_id가 다릅니다
--id_type 은 응답의 사용자 필드(예: creator_id, owner_id) ID 유형을 지정합니다


union_id — 동일한 개발자의 앱 전체에서 사용자를 식별합니다. 동일 개발자의 여러 앱 간에 같은 사용자를 연결할 때 유용합니다

user_id — 테넌트 내의 사용자를 식별합니다. 테넌트의 모든 앱이 공유합니다(contact:user.employee_id:readonly 범위 필요)

대부분의 경우 기본 open_id를 그대로 사용하세요. 앱 또는 테넌트 간에 사용자를 연결해야 할 때만 변경하십시오
:::


- **예시**:

현재 앱 정보 조회(--appid me 와 동일)

```sh
x feishu abot info
```

특정 앱의 정보 조회

```sh
x feishu abot info --appid <app_id>
```

- **사용법**:

```sh
x feishu abot info [OPTIONS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--appid` &lt;app_id&gt; |  | App ID (기본값 me, 현재 앱) |
| `--lang` &lt;lang&gt; |  | 언어(zh_cn / en_us / ja_jp, 기본값 zh_cn) |
| `--id_type` &lt;id_type&gt; |  | 사용자 ID 유형 (open_id / union_id / user_id, 기본값 open_id) |


### x feishu abot send

Feishu 지능형 봇을 사용하여 메시지 보내기


- **예시**:

지정된 채팅으로 텍스트 메시지 보내기

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

지정된 채팅으로 이미지 메시지 보내기

```sh
x feishu abot send --image --chatid <chat_id> /path/to/image.png
```

지정된 채팅으로 파일 보내기

```sh
x feishu abot send --file --chatid <chat_id> /path/to/file.pdf
```

파일에서 Markdown 카드 보내기 (코드 블록과 테이블을 포함한 전체 Markdown)

```sh
x feishu abot send --card --chatid <chat_id> -f ./README.md
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x feishu abot send --text](#x-feishu-abot-send-text) | 지정된 채팅으로 텍스트 메시지 보내기 |
| [x feishu abot send --image](#x-feishu-abot-send-image) | 지정된 채팅으로 이미지 메시지 보내기 |
| [x feishu abot send --file](#x-feishu-abot-send-file) | 지정된 채팅으로 파일 보내기 |
| [x feishu abot send --card](#x-feishu-abot-send-card) | Markdown 카드 메시지 보내기 (Feishu Schema 2.0 대화형 카드, 코드 블록과 테이블을 포함한 전체 Markdown 지원) |


### x feishu abot send --text

지정된 채팅으로 텍스트 메시지 보내기


- **예시**:

지정된 채팅으로 텍스트 메시지 보내기

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

--messageid를 사용하면 전송하는 대신 해당 메시지에 답장합니다

```sh
x feishu abot send --text --messageid <message_id> "Hello"
```

텍스트 메시지를 보내고 데이터 파일에 저장하기

```sh
x feishu abot send --text --chatid <chat_id> --fp "Hello"
```

- **사용법**:

```sh
x feishu abot send --text [OPTIONS] [FLAGS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | Chat ID |
| `--messageid` &lt;message_id&gt; |  | 대상 메시지 ID. 설정하면 해당 메시지에 대한 답장으로 전송 (reply API를 사용하므로 --chatid는 생략 가능) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--fp` | 전송한 메시지 내용을 데이터 파일에 기록한다 |


### x feishu abot send --image

지정된 채팅으로 이미지 메시지 보내기


- **예시**:

지정된 채팅으로 이미지 메시지 보내기

```sh
x feishu abot send --image --chatid <chat_id> /path/to/image.png
```

이미지를 보내고 데이터 파일에 저장하기

```sh
x feishu abot send --image --chatid <chat_id> --fp /path/to/image.png
```

- **사용법**:

```sh
x feishu abot send --image [OPTIONS] [FLAGS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | Chat ID |
| `--messageid` &lt;message_id&gt; |  | 대상 메시지 ID. 설정하면 해당 메시지에 대한 답장으로 전송 (reply API를 사용하므로 --chatid는 생략 가능) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--fp` | 이미지의 로컬 복사본을 저장하고 경로를 데이터 파일에 기록하기 |


### x feishu abot send --file

지정된 채팅으로 파일 보내기


- **예시**:

지정된 채팅으로 파일 보내기

```sh
x feishu abot send --file --chatid <chat_id> /path/to/file.pdf
```

파일을 보내고 데이터 파일에 저장하기

```sh
x feishu abot send --file --chatid <chat_id> --fp /path/to/file.pdf
```

- **사용법**:

```sh
x feishu abot send --file [OPTIONS] [FLAGS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | Chat ID |
| `--messageid` &lt;message_id&gt; |  | 대상 메시지 ID. 설정하면 해당 메시지에 대한 답장으로 전송 (reply API를 사용하므로 --chatid는 생략 가능) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--fp` | 파일의 로컬 복사본을 저장하고 경로를 데이터 파일에 기록하기 |


### x feishu abot send --card

Markdown 카드 메시지 보내기 (Feishu Schema 2.0 대화형 카드, 코드 블록과 테이블을 포함한 전체 Markdown 지원)


- **예시**:

Markdown 파일을 카드로 보내기 (가장 일반적인 경우)

```sh
x feishu abot send --card --chatid <chat_id> -f ./README.md
```

한 줄 Markdown 문자열 보내기 (굵게, 링크, 이모지 지원)

```sh
x feishu abot send --card --chatid <chat_id> '**任务完成** ✅ 详见 [构建报告](https://github.com/x-cmd/x-cmd)'
```

stdin의 명령 출력을 카드 본문으로 파이프한다

```sh
git log --oneline -10 | x feishu abot send --card --chatid <chat_id> -
```

- **사용법**:

```sh
x feishu abot send --card [OPTIONS] [FLAGS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | Chat ID |
| `--messageid` &lt;message_id&gt; |  | 대상 메시지 ID. 설정하면 해당 메시지에 대한 답장으로 전송 (reply API를 사용하므로 --chatid는 생략 가능) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-f`, `--file` &lt;path&gt; | 파일에서 Markdown 내용을 읽는다 |
| `--fp` | 전송한 카드 내용을 데이터 파일에 기록한다 |
| `-j`, `--json` | Feishu API의 원본 JSON 응답을 출력한다 |


### x feishu abot reply

Feishu 지능형 봇을 사용하여 지정된 메시지에 답장하기


- **예시**:

지정된 메시지에 답장하기

```sh
x feishu abot reply --msgid <message_id> "Hello"
```

지정된 메시지를 스레드 형식으로 답장하기

```sh
x feishu abot reply --msgid <message_id> --thread "Hello"
```

- **사용법**:

```sh
x feishu abot reply [OPTIONS] [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 텍스트 내용으로 답변한다 (Markdown 지원) |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | 답변할 메시지 ID |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--thread` | 스레드 형식으로 답변한다 |
| `-j`, `--json` | Feishu API의 원본 JSON 응답을 출력한다 |


### x feishu abot reaction

메시지의 이모지 반응을 관리한다



::: tip 사용 가능한 emoji_type 값은 Feishu 이모지 참조를 확인하십시오:
https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1/message-reaction/emojis-introduce

자주 쓰는 값: SMILE, THUMBSUP, DONE, OK, HEART 등

add는 rm에 필요한 reaction_id를 반환합니다. 본인이 추가한 반응만 제거할 수 있습니다
:::


- **예시**:

지정된 메시지에 THUMBSUP 반응 추가

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

메시지에서 지정된 이모지 반응을 제거한다

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x feishu abot reaction add](#x-feishu-abot-reaction-add) | 지정된 메시지에 이모지 반응 추가 |
| [x feishu abot reaction rm](#x-feishu-abot-reaction-rm) | 지정된 메시지에서 이모지 반응을 제거한다 |


### x feishu abot reaction add

지정된 메시지에 이모지 반응 추가


- **예시**:

지정된 메시지에 THUMBSUP 반응 추가

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

지정된 메시지에 SMILE 반응 추가

```sh
x feishu abot reaction add --msgid <message_id> SMILE
```

- **사용법**:

```sh
x feishu abot reaction add [OPTIONS] [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 이모지 유형(예: SMILE, THUMBSUP, DONE) |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | 대상 메시지 ID |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-j`, `--json` | Feishu API의 원본 JSON 응답을 출력한다 |


### x feishu abot reaction rm

지정된 메시지에서 이모지 반응을 제거한다


- **예시**:

메시지에서 지정된 이모지 반응을 제거한다

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

- **사용법**:

```sh
x feishu abot reaction rm [OPTIONS] [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 삭제할 반응 ID (reaction add 가 반환) |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | 대상 메시지 ID |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-j`, `--json` | Feishu API의 원본 JSON 응답을 출력한다 |


### x feishu abot service

스마트 봇의 리스너 서비스를 관리한다



::: tip 리스닝 모드는 두 가지입니다:
1. --admin — 개인 채팅 모드(기본값). 봇 생성자와 봇 사이의 개인 채팅을 수신합니다

   첫 실행 시 owner chat_id 설정이 필요하며, 서비스 이름: x-feishu-admin-listener

   설정 명령: x feishu --cfg chatid=&lt;chat_id&gt;
2. --group — 그룹 채팅 모드

   chat_id 없음: 모든 그룹 목록을 자동으로 가져와 각 그룹을 수신하며, 서비스 이름: x-feishu-group-listener

   chat_id 있음: 지정한 그룹을 수신하며, 서비스 이름: x-feishu-group-&lt;chat_id&gt;-listener
:::

::: tip
chat_id를 얻는 방법: 페이지 -&gt; 오른쪽 위 설정 -&gt; 아래에서 찾을 수 있습니다
:::


- **예시**:

리스너 서비스 시작(1:1 채팅 모드)

```sh
x feishu abot service start
```

1:1 채팅 모드로 시작

```sh
x feishu abot service start --admin
```

그룹 채팅 모드로 시작하여 모든 그룹을 청취

```sh
x feishu abot service start --group
```

그룹 채팅 모드로 시작하여 지정된 그룹의 메시지를 청취

```sh
x feishu abot service start --group <chat_id>
```

리스너 서비스 중지(1:1 채팅 모드)

```sh
x feishu abot service stop
```

그룹 채팅 모드 리스너 서비스 중지

```sh
x feishu abot service stop --group
```

리스너 서비스 상태 확인(개인 채팅 모드)

```sh
x feishu abot service status
```

그룹 채팅 모드 서비스 상태 확인

```sh
x feishu abot service status --group
```

리스너 서비스를 재시작하기 (비공개 채팅 모드)

```sh
x feishu abot service restart
```

지정된 채팅의 서비스 로그 보기

```sh
x feishu abot service log <chat_id>
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x feishu abot service start](#x-feishu-abot-service-start) | 지능형 봇 리스너 서비스 시작 |
| [x feishu abot service stop](#x-feishu-abot-service-stop) | 지능형 봇 리스너 서비스 중지 |
| [x feishu abot service restart](#x-feishu-abot-service-restart) | 지능형 봇의 리스너 서비스를 재시작하기 |
| [x feishu abot service status](#x-feishu-abot-service-status) | 지능형 봇 리스너 서비스 상태 표시 |
| [x feishu abot service log](#x-feishu-abot-service-log) | 지능형 봇의 리스너 서비스 로그 표시하기 |


### x feishu abot service start

지능형 봇 리스너 서비스 시작


- **예시**:

지능형 봇 리스너 서비스 시작(1:1 채팅 모드)

```sh
x feishu abot service start
```

1:1 채팅 모드로 시작

```sh
x feishu abot service start --admin
```

그룹 채팅 모드로 시작하여 모든 그룹을 청취

```sh
x feishu abot service start --group
```

그룹 채팅 모드로 시작하여 지정된 그룹의 메시지를 청취

```sh
x feishu abot service start --group <chat_id>
```

- **사용법**:

```sh
x feishu abot service start [OPTIONS] [FLAGS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--group` |  | 그룹 채팅 모드로 시작하며, chat_id가 지정되지 않으면 모든 그룹을 청취 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--admin` | 1:1 채팅 모드로 시작 |


### x feishu abot service stop

지능형 봇 리스너 서비스 중지


- **예시**:

리스너 서비스 중지(1:1 채팅 모드)

```sh
x feishu abot service stop
```

1:1 채팅 모드 리스너 서비스 중지

```sh
x feishu abot service stop --admin
```

그룹 채팅 모드 리스너 서비스 중지

```sh
x feishu abot service stop --group
```

지정된 그룹의 리스너 서비스 중지

```sh
x feishu abot service stop --group <chat_id>
```

- **사용법**:

```sh
x feishu abot service stop [OPTIONS] [FLAGS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--group` |  | 그룹 채팅 모드 리스너 서비스 중지 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--admin` | 1:1 채팅 모드 리스너 서비스 중지 |


### x feishu abot service restart

지능형 봇의 리스너 서비스를 재시작하기


- **예시**:

리스너 서비스를 재시작하기 (비공개 채팅 모드)

```sh
x feishu abot service restart
```

비공개 채팅 모드로 재시작하기

```sh
x feishu abot service restart --admin
```

그룹 채팅 모드로 재시작하기

```sh
x feishu abot service restart --group
```

지정된 그룹에 대해 그룹 채팅 모드로 재시작하기

```sh
x feishu abot service restart --group <chat_id>
```

- **사용법**:

```sh
x feishu abot service restart [OPTIONS] [FLAGS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--group` |  | 그룹 채팅 모드로 재시작하기 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--admin` | 비공개 채팅 모드로 재시작하기 |


### x feishu abot service status

지능형 봇 리스너 서비스 상태 표시


- **예시**:

리스너 서비스 상태 확인(개인 채팅 모드)

```sh
x feishu abot service status
```

개인 채팅 모드 서비스 상태 확인

```sh
x feishu abot service status --admin
```

그룹 채팅 모드 서비스 상태 확인

```sh
x feishu abot service status --group
```

지정된 그룹의 리스너 서비스 상태 확인

```sh
x feishu abot service status --group <chat_id>
```

- **사용법**:

```sh
x feishu abot service status [OPTIONS] [FLAGS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--group` |  | 그룹 채팅 모드 서비스 상태 확인 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--admin` | 개인 채팅 모드 서비스 상태 확인 |


### x feishu abot service log

지능형 봇의 리스너 서비스 로그 표시하기


- **사용법**:

```sh
x feishu abot service log [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Chat ID(`x feishu group ls` 로 조회) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-n` | 마지막 n 줄 표시 |
| `-f` | 로그 출력 따라가기 |


### x feishu abot data

스마트 봇의 데이터 파일을 관리한다


- **예시**:

지정된 채팅의 데이터 파일 경로 표시하기

```sh
x feishu abot data which <chat_id>
```

전송한 메시지 기록을 출력한다

```sh
x feishu abot data get <chat_id>
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x feishu abot data get](#x-feishu-abot-data-get) | 전송한 메시지 기록을 출력한다 |


### x feishu abot data get

전송한 메시지 기록을 출력한다


- **예시**:

지정된 채팅의 전송 메시지 기록을 출력한다

```sh
x feishu abot data get <chat_id>
```

- **사용법**:

```sh
x feishu abot data get <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Chat ID |
