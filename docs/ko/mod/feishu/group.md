---
url: /ko/mod/feishu/group.md
---
# x feishu group

Feishu 그룹을 나열하고 그룹 정보와 멤버를 조회

## 예시

Feishu 그룹 목록 조회

```sh
x feishu group ls
```

지정된 그룹의 정보 조회

```sh
x feishu group info --chatid <chat_id>
```

그룹을 JSON 형식으로 나열한다

```sh
x feishu group ls --json
```

지정된 그룹의 멤버를 나열한다

```sh
x feishu group member ls --chatid <chat_id>
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x feishu group ls](#x-feishu-group-ls) | Feishu 그룹 목록 조회 |
| [x feishu group info](#x-feishu-group-info) | 지정된 그룹의 기본 정보 조회 |
| [x feishu group member](#x-feishu-group-member) | 지정된 그룹의 멤버를 나열한다 |


### x feishu group ls

Feishu 그룹 목록 조회


- **예시**:

모든 Feishu 그룹 나열

```sh
x feishu group ls
```

그룹을 JSON 형식으로 나열한다

```sh
x feishu group ls --json
```

생성 시간 오름차순 정렬

```sh
x feishu group ls --sort ByCreateTimeAsc
```

- **사용법**:

```sh
x feishu group ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--sort` &lt;type&gt; | 정렬 유형 |
| `--page` &lt;size&gt; | 페이지 크기 |
| `--json` | JSON 형식으로 출력한다 |


### x feishu group info

지정된 그룹의 기본 정보 조회


- **예시**:

지정된 그룹의 정보 조회

```sh
x feishu group info --chatid <chat_id>
```

그룹 정보를 JSON 형식으로 조회

```sh
x feishu group info --chatid <chat_id> --json
```

- **사용법**:

```sh
x feishu group info [OPTIONS] [FLAGS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | 그룹 chat_id(`x feishu group ls` 로 조회 가능) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--json` | JSON 형식으로 출력한다 |


### x feishu group member

지정된 그룹의 멤버를 나열한다


- **예시**:

지정된 그룹의 멤버를 나열한다

```sh
x feishu group member ls --chatid <chat_id>
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x feishu group member ls](#x-feishu-group-member-ls) | 지정된 그룹의 멤버를 나열한다 |


### x feishu group member ls

지정된 그룹의 멤버를 나열한다


- **예시**:

지정된 그룹 chat_id의 멤버를 나열한다

```sh
x feishu group member ls --chatid <chat_id>
```

그룹 멤버를 JSON 형식으로 나열

```sh
x feishu group member ls --chatid <chat_id> --json
```

- **사용법**:

```sh
x feishu group member ls [OPTIONS] [FLAGS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | 그룹 chat_id(`x feishu group ls` 로 조회 가능) |
| `--page` &lt;size&gt; |  | 페이지 크기 (최대 100) |
| `--id-type` &lt;type&gt; |  | 멤버 ID 유형 (open_id / union_id / user_id, 기본값 open_id) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--json` | JSON 형식으로 출력한다 |
