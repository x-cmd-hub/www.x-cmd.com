---
url: /ko/mod/gt/repo-hook.md
---
# x gt repo hook

저장소 웹훅 관리

## 예시

저장소 &lt;owner/repo&gt; 의 기본 푸시 웹훅 설정

```sh
x gt repo hook create --repo <owner/repo> --url <remote url>
```

저장소 &lt;owner/repo&gt; 의 이슈 웹훅만 설정

```sh
x gt repo hook create --repo <owner/repo> --url <remote url> --no_push_events --issues_events
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gt repo hook ls](#x-gt-repo-hook-ls) | 저장소 웹훅 목록 |
| [x gt repo hook create](#x-gt-repo-hook-create) | 저장소 웹훅 생성 |
| [x gt repo hook info](#x-gt-repo-hook-info) | 저장소 웹훅 상세 정보 표시 |
| [x gt repo hook edit](#x-gt-repo-hook-edit) | 저장소 웹훅 설정 수정 |
| [x gt repo hook rm](#x-gt-repo-hook-rm) | 저장소 웹훅 삭제 |
| [x gt repo hook test](#x-gt-repo-hook-test) | 저장소 웹훅 URL 연결 테스트 |


### x gt repo hook ls

저장소 웹훅 목록


- **사용법**:

```sh
x gt repo hook ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |
| `--csv` | csv 데이터 출력 |
| `--yml` | yml 데이터 출력 |


### x gt repo hook create

저장소 웹훅 생성


- **예시**:

저장소 &lt;owner/repo&gt; 의 기본 푸시 웹훅 설정

```sh
x gt repo hook create --repo <owner/repo> --url <remote url>
```

저장소 &lt;owner/repo&gt; 의 이슈 웹훅만 설정

```sh
x gt repo hook create --repo <owner/repo> --url <remote url> --no_push_events --issues_events
```

- **사용법**:

```sh
x gt repo hook create [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--url` &lt;url&gt; | 원격 HTTP URL |
| `--encryption_type` &lt;password,signkey&gt; | 암호화 방식 |
| `--password` &lt;password&gt; | 악의적인 요청을 막기 위해 비밀번호가 포함된 URL 요청 |
| `--no_push_events` | 코드 푸시 이벤트 끄기(기본값은 코드 푸시 이벤트) |
| `--tag_push_events` | 태그 푸시 이벤트 켜기 |
| `--issues_events` | 이슈 생성/종료 이벤트 켜기 |
| `--note_events` | 코드/이슈 댓글 이벤트 켜기 |
| `--merge_requests_events` | 병합 요청/병합 완료 이벤트 켜기 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo hook info

저장소 웹훅 상세 정보 표시


- **사용법**:

```sh
x gt repo hook info [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 웹훅 ID (`x gt repo hook ls`로 확인) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo hook edit

저장소 웹훅 설정 수정


- **사용법**:

```sh
x gt repo hook edit|ed [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 웹훅 ID (`x gt repo hook ls`로 확인) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--url` &lt;url&gt; | 원격 HTTP URL |
| `--encryption_type` &lt;password,signkey&gt; | 암호화 방식 |
| `--password` &lt;password&gt; | 악의적인 요청을 막기 위해 비밀번호가 포함된 URL 요청 |
| `--no_push_events` | 코드 푸시 이벤트 끄기(기본값은 코드 푸시 이벤트) |
| `--tag_push_events` | 태그 푸시 이벤트 켜기 |
| `--issues_events` | 이슈 생성/종료 이벤트 켜기 |
| `--note_events` | 코드/이슈 댓글 이벤트 켜기 |
| `--merge_requests_events` | 병합 요청/병합 완료 이벤트 켜기 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo hook rm

저장소 웹훅 삭제


- **사용법**:

```sh
x gt repo hook rm [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 웹훅 ID (`x gt repo hook ls`로 확인) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--yes`, `-y` | 삭제 확인 알림 무시 |


### x gt repo hook test

저장소 웹훅 URL 연결 테스트


- **사용법**:

```sh
x gt repo hook test [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 웹훅 ID (`x gt repo hook ls`로 확인) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
