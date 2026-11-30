---
url: /ko/mod/gl/repo-hook.md
---
# x gl repo hook

저장소 훅 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gl repo hook ls](#x-gl-repo-hook-ls) | 저장소 훅 목록 표시 |
| [x gl repo hook info](#x-gl-repo-hook-info) | 저장소 훅 정보 출력 |
| [x gl repo hook create](#x-gl-repo-hook-create) | 저장소 훅 생성 |
| [x gl repo hook edit](#x-gl-repo-hook-edit) | 저장소 훅 편집 |
| [x gl repo hook rm](#x-gl-repo-hook-rm) | 저장소 훅 제거 |


### x gl repo hook ls

저장소 훅 목록 표시


- **사용법**:

```sh
x gl repo hook ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo hook info

저장소 훅 정보 출력


- **예시**:

&lt;owner/repo&gt; 저장소에서 id 16533 훅 정보 가져오기

```sh
x gl repo hook info --repo <owner/repo> 16533
```

- **사용법**:

```sh
x gl repo hook info [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 훅의 고유 식별자 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo hook create

저장소 훅 생성


- **예시**:

&lt;owner/repo&gt; 저장소에 url &lt;url&gt;을 가진 훅 추가

```sh
x gl repo hook create --repo <owner/repo> --url <url>
```

- **사용법**:

```sh
x gl repo hook create [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--url` | 훅 URL |
| `--token` | 수신 페이로드를 검증할 시크릿 토큰 |
| `--push_events_branch_filter` | 일치하는 브랜치의 push 이벤트에서만 훅 실행 |
| `--issues_events` | 이슈 이벤트에서 훅 실행 |
| `--job_events` | 잡 이벤트에서 훅 실행 |
| `--note_events` | 노트 이벤트에서 훅 실행 |
| `--push_events` | push 이벤트에서 훅 실행 |
| `--pipeline_events` | 파이프라인 이벤트에서 훅 실행 |
| `--tag_push_events` | 태그 push 이벤트에서 훅 실행 |
| `--wiki_page_events` | Wiki 이벤트에서 훅 실행 |
| `--deployment_events` | Wiki 이벤트에서 훅 실행 |
| `--merge_requests_events` | Wiki 이벤트에서 훅 실행 |
| `--enable_ssl_verification` | 훅을 실행할 때 SSL 확인 수행 |
| `--confidential_note_events` | 비공개 노트 이벤트에서 훅 실행 |
| `--confidential_issues_events` | 비공개 이슈 이벤트에서 훅 실행 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo hook edit

저장소 훅 편집


- **예시**:

&lt;owner/repo&gt; 저장소에서 id 16533 훅의 url 편집

```sh
x gl repo hook edit --repo <owner/repo> --url <url> 16533
```

- **사용법**:

```sh
x gl repo hook edit|ed [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 훅의 고유 식별자 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--url` | 훅 URL |
| `--token` | 수신 페이로드를 검증할 시크릿 토큰 |
| `--push_events_branch_filter` | 일치하는 브랜치의 push 이벤트에서만 훅 실행 |
| `--issues_events` | 이슈 이벤트에서 훅 실행 |
| `--job_events` | 잡 이벤트에서 훅 실행 |
| `--note_events` | 노트 이벤트에서 훅 실행 |
| `--push_events` | push 이벤트에서 훅 실행 |
| `--pipeline_events` | 파이프라인 이벤트에서 훅 실행 |
| `--releases_events` | 릴리스 이벤트에서 훅 실행 |
| `--tag_push_events` | 태그 push 이벤트에서 훅 실행 |
| `--wiki_events` | Wiki 이벤트에서 훅 실행 |
| `--deployment_events` | Wiki 이벤트에서 훅 실행 |
| `--merge_requests_events` | Wiki 이벤트에서 훅 실행 |
| `--enable_ssl_verification` | 훅을 실행할 때 SSL 확인 수행 |
| `--confidential_note_events` | 비공개 노트 이벤트에서 훅 실행 |
| `--confidential_issues_events` | 비공개 이슈 이벤트에서 훅 실행 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo hook rm

저장소 훅 제거


- **예시**:

&lt;owner/repo&gt; 저장소에서 id 16533 머지 요청 제거

```sh
x gl repo hook rm --repo <owner/repo> 16533
```

- **사용법**:

```sh
x gl repo hook rm [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 훅의 고유 식별자 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--yes`, `-y` | 삭제 확인 프롬프트 무시 |
