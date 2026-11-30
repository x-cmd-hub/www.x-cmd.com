---
url: /ko/mod/lms/chat.md
---
# x lms chat

LM Studio 와 채팅하기

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x lms chat request](#x-lms-chat-request) | 요청 보내기 |


### x lms chat request

요청 보내기


- **사용법**:

```sh
x lms chat request [OPTIONS] [FLAGS] [SUB_COMMAND] <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | 매개변수 내용이 공백으로 연결되어 질문으로 AI에 전송됩니다 |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--temperature`, `-t` |  | 모델이 생성하는 결과의 다양성을 제어합니다. 값은 0 이상이어야 하며, 온도가 높을수록 모델이 더 무작위적으로 동작합니다 |
| `--seed` |  | 작업의 재현성을 제어합니다. 같은 시드와 작업 매개변수를 전달하면 같은 결과가 나오지만, 드물게는 다를 수 있습니다. 시드를 지정하지 않으면 자동으로 생성됩니다. |
| `--maxtoken` |  | 모델 응답의 최대 토큰 길이를 제어합니다 |
| `--jina` |  | jina reader를 통해 웹페이지 내용을 컨텍스트로 AI에 전달합니다 |
| `--ddgo` |  | ddgo 검색 결과를 컨텍스트로 AI에 전달합니다 |
| `--tldr` |  | tldr 내용을 컨텍스트로 AI에 전달합니다 |
| `--eval` |  | 명령 실행 결과를 컨텍스트로 AI에 전달합니다 |
| `-e` |  | 변수 값을 컨텍스트로 AI에 전달합니다 |
| `--file`, `-f` |  | 파일 내용을 컨텍스트로 AI에 전달합니다 |
| `--kv` |  | 키-값 쌍을 컨텍스트로 AI에 전달합니다 |
| `--session` |  | 세션 값을 지정합니다 |
| `--minion` |  | minion 파일을 지정합니다 |
| `--history`, `-n` |  | 컨텍스트로 전달할 기록 개수를 지정합니다 |
| `--model` |  | AI 모델을 지정합니다 |
| `-p`, `--pipe` |  | 파이프로 들어오는 내용을 받을지 지정합니다 |
| `--tool`, `--allowed-tools` |  | 허용할 도구 이름의 쉼표 구분 목록 (예: "writefile,writefile,shcmd") |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-P`, `--nopipe` | 파이프로 들어오는 내용을 받지 않음을 지정합니다 |
| `-c` | AI에 요청 내용을 보내기 전에 확인합니다 |
| `--edit` | 터미널에서 요청 내용을 편집합니다 |
| `--question` | 요청 내용 |
| `--reasoning` | AI의 추론 과정을 표시합니다 |
| `--no-reasoning` | AI의 추론 과정을 표시하지 않음, 기본값은 켜짐 |
| `--stream` | 스트리밍 출력을 사용합니다. 기본값은 켜짐 |
| `--no-stream` | 스트리밍 출력을 사용하지 않습니다 |
| `--require-question` | 빈 요청 내용을 허용하지 않습니다 |
| `--start-with-repl` | 요청을 보내기 전에 REPL 모드로 시작합니다 |
| `--end-with-repl` | 요청을 보낸 후 REPL 모드로 시작합니다 (대화형 모드의 기본 동작) |
| `--start-without-repl` | 요청을 보내기 전에 REPL 모드로 시작하지 않습니다 |
| `--end-without-repl` | 요청을 보낸 후 REPL 모드로 시작하지 않습니다 |
| `--without-repl` | REPL 모드를 시작하지 않습니다 |


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x lms chat request request](#x-lms-chat-request-request) |  |


### x lms chat request request




- **사용법**:

```sh
x lms chat request request
```