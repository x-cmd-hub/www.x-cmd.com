---
url: /ko/mod/gt/repo-issue.md
---
# x gt repo issue

저장소 이슈 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gt repo issue ls](#x-gt-repo-issue-ls) | 저장소 이슈 목록 |
| [x gt repo issue info](#x-gt-repo-issue-info) | 저장소 이슈 상세 정보 가져오기 |
| [x gt repo issue log](#x-gt-repo-issue-log) | 저장소 이슈 로그 목록 |
| [x gt repo issue comment](#x-gt-repo-issue-comment) | 이슈 댓글 관리 |


### x gt repo issue ls

저장소 이슈 목록


- **사용법**:

```sh
x gt repo issue ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--direction` &lt;desc,asc&gt; | 정렬 방향 |
| `--sort` &lt;created,updated&gt; | 정렬 방식 |
| `--state` &lt;all,...&gt; | 이슈 상태 |
| `--labels` &lt;labels(separator ,)&gt; | 라벨로 필터링 |
| `--assignee` &lt;username&gt; | 담당자 |
| `--creator` &lt;username&gt; | 생성자 |
| `--program` &lt;project_name&gt; | 프로젝트 이름 |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo issue info

저장소 이슈 상세 정보 가져오기


- **사용법**:

```sh
x gt repo issue info [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 이슈 번호(대소문자 구분, # 제외) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo issue log

저장소 이슈 로그 목록


- **사용법**:

```sh
x gt repo issue log [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 이슈 번호(대소문자 구분, # 제외) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--sort` &lt;desc,asc&gt; | 정렬 방향 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo issue comment

이슈 댓글 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gt repo issue comment ls](#x-gt-repo-issue-comment-ls) | 모든 댓글 목록 |
| [x gt repo issue comment create](#x-gt-repo-issue-comment-create) | 댓글 생성 |
| [x gt repo issue comment edit](#x-gt-repo-issue-comment-edit) | 댓글 수정 |
| [x gt repo issue comment rm](#x-gt-repo-issue-comment-rm) | 댓글 삭제 |


### x gt repo issue comment ls

모든 댓글 목록


- **사용법**:

```sh
x gt repo issue comment ls [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 이슈 번호(대소문자 구분, # 제외) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--since` &lt;ISO 8601&gt; | 시작 날짜 |
| `--order` &lt;asc,desc&gt; | 정렬 방향 |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo issue comment create

댓글 생성


- **사용법**:

```sh
x gt repo issue comment create [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 이슈 번호(대소문자 구분, # 제외) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--body` &lt;body&gt; | 댓글 내용 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo issue comment edit

댓글 수정


- **사용법**:

```sh
x gt repo issue comment edit|ed [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 이슈 번호(대소문자 구분, # 제외) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--body` &lt;body&gt; | 댓글 내용 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo issue comment rm

댓글 삭제


- **사용법**:

```sh
x gt repo issue comment rm [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 이슈 번호(대소문자 구분, # 제외) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
