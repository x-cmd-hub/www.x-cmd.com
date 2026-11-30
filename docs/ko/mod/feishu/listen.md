---
url: /ko/mod/feishu/listen.md
---
# x feishu listen

Feishu 메시지를 위한 롱 폴링 리스너


::: tip 리스닝 모드는 두 가지입니다:
1. --admin — 개인 채팅 모드(기본값). 봇 생성자와 봇 사이의 개인 채팅을 수신합니다
2. --group — 그룹 채팅 모드. chat_id를 지정하지 않으면 모든 그룹 목록을 자동으로 가져와 각 그룹을 수신합니다
:::

::: tip 출력 모드는 두 가지입니다:
1. --fp — 수신한 메시지를 데이터 파일에 저장합니다(기본 경로 ~/.x-cmd-feishu/data_&lt;chat_id&gt;.tsv)
2. --json — 메시지를 JSON 형식으로 표준 출력에 출력합니다
:::


## 예시

Feishu 메시지용 long polling 리스너 시작(1:1 채팅 모드)

```sh
x feishu listen
```

개인 채팅 모드로 수신한다

```sh
x feishu listen --admin
```

그룹 채팅 모드로 모든 그룹 메시지를 수신한다

```sh
x feishu listen --group
```

그룹 채팅 모드로 지정된 그룹의 메시지를 수신한다

```sh
x feishu listen --group <chat_id>
```

리스너를 시작하고 메시지를 데이터 파일에 저장

```sh
x feishu listen --fp
```

메시지를 JSON 형식으로 출력한다

```sh
x feishu listen --json
```

## 사용법

```sh
x feishu listen [OPTIONS] [FLAGS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--group` |  | 그룹 채팅 모드로 수신한다. chat_id가 지정되지 않으면 전체 그룹 목록을 자동으로 가져온다 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--admin` | 개인 채팅 모드로 수신한다 |
| `--fp` | 받은 메시지를 데이터 파일에 저장하기 |
| `--json` | 메시지를 JSON 형식으로 출력한다 |
