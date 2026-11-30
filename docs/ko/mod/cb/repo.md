---
url: /ko/mod/cb/repo.md
---
# x cb repo

저장소 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x cb repo ls](#x-cb-repo-ls) | 대화형 UI로 소유자의 저장소 표시 |
| [x cb repo ll](#x-cb-repo-ll) | 터미널 테이블로 소유자의 저장소 표시 |
| [x cb repo info](#x-cb-repo-info) | 저장소 정보 표시 |
| [x cb repo cl](#x-cb-repo-cl) | 저장소 복제 |
| [x cb repo create](#x-cb-repo-create) | 저장소 생성 |
| [x cb repo edit](#x-cb-repo-edit) | 저장소 설정 편집 |
| [x cb repo tag](#x-cb-repo-tag) | 저장소 태그 목록 표시 |
| [x cb repo team](#x-cb-repo-team) | 저장소 팀 관리 |
| [x cb repo rm](#x-cb-repo-rm) | 저장소 삭제 |
| [x cb repo collaborator](#x-cb-repo-collaborator) | 저장소 공동 작업자 관리 |
| [x cb repo branch](#x-cb-repo-branch) | 저장소 브랜치 관리 |
| [x cb repo pr](#x-cb-repo-pr) | 저장소 풀 리퀘스트 관리 |
| [x cb repo hook](#x-cb-repo-hook) | 저장소 웹훅 관리 |
| [x cb repo release](#x-cb-repo-release) | 저장소 릴리스 관리 |


### x cb repo ls

대화형 UI로 소유자의 저장소 표시



`x cb repo ls` 는 여러 명령을 하나로 합친 복합 명령으로 편리하게 사용할 수 있습니다
* `x cb user repo ls`
* `x cb org repo ls`



더 많은 제어 옵션이 필요하면 해당 명령을 사용하세요


- **예시**:

현재 사용자의 저장소를 목록으로 표시

```sh
x cb repo ls
```

대화형 UI를 사용해 조직의 저장소 목록 표시

```sh
x cb repo ls <org_path>
```

- **사용법**:

```sh
x cb repo ls
```

### x cb repo ll

터미널 테이블로 소유자의 저장소 표시


- **사용법**:

```sh
x cb repo ll
```

### x cb repo info

저장소 정보 표시


- **사용법**:

```sh
x cb repo info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;소유자 경로&gt;/&lt;저장소 경로&gt; |


### x cb repo cl

저장소 복제


- **사용법**:

```sh
x cb repo cl|clone <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;소유자&gt;/&lt;저장소&gt; |


### x cb repo create

저장소 생성



`x cb repo create` 는 여러 명령을 하나로 합친 복합 명령으로 편리하게 사용할 수 있습니다
* `x cb user repo create`
* `x cb org repo create`

더 많은 제어 옵션이 필요하거나 스크립트에서 사용하려면 해당 명령을 사용하세요


- **예시**:

x-cmd 라는 공개 저장소 생성

```sh
x cb repo create --access public x-cmd
```

- **사용법**:

```sh
x cb repo create <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x cb repo edit

저장소 설정 편집


- **예시**:

x-cmd 저장소를 비공개 저장소로 변경

```sh
x cb repo edit --access private user/x-cmd
```

저장소 "x-cmd"를 "myrepo"로 이름 변경

```sh
x cb repo edit --name myrepo user/x-cmd
```

- **사용법**:

```sh
x cb repo edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;소유자 경로&gt;/&lt;저장소 경로&gt; |


### x cb repo tag

저장소 태그 목록 표시


- **사용법**:

```sh
x cb repo tag
```

### x cb repo team

저장소 팀 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x cb repo team ls](#x-cb-repo-team-ls) | 저장소 팀 목록 표시 |
| [x cb repo team add](#x-cb-repo-team-add) | 저장소에 팀 추가 |
| [x cb repo team rm](#x-cb-repo-team-rm) | 저장소에서 팀 삭제 |


### x cb repo team ls

저장소 팀 목록 표시


- **사용법**:

```sh
x cb repo team ls
```

### x cb repo team add

저장소에 팀 추가


- **예시**:

&lt;repo&gt; 저장소에 팀 추가

```sh
x cb repo team add --repo <owner/repo> --team <team_name>
```

- **사용법**:

```sh
x cb repo team add
```

### x cb repo team rm

저장소에서 팀 삭제


- **예시**:

기존 &lt;repo&gt; 저장소를 팀에 추가

```sh
x cb repo team rm --repo <owner/repo> --team <team_name>
```

- **사용법**:

```sh
x cb repo team rm
```

### x cb repo rm

저장소 삭제


- **사용법**:

```sh
x cb repo rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;소유자 경로&gt;/&lt;저장소 경로&gt; |


### x cb repo collaborator

저장소 공동 작업자 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x cb repo collaborator ls](#x-cb-repo-collaborator-ls) | 대화형 UI로 저장소 공동 작업자 표시 |
| [x cb repo collaborator ll](#x-cb-repo-collaborator-ll) | 터미널 테이블로 저장소 공동 작업자 표시 |
| [x cb repo collaborator add](#x-cb-repo-collaborator-add) | 저장소에 공동 작업자 추가 |
| [x cb repo collaborator edit](#x-cb-repo-collaborator-edit) | 저장소 공동 작업자 권한 편집 |
| [x cb repo collaborator rm](#x-cb-repo-collaborator-rm) | 저장소에서 공동 작업자 삭제 |


### x cb repo collaborator ls

대화형 UI로 저장소 공동 작업자 표시


- **예시**:

대화형 UI로 &lt;owner&gt;/&lt;repo&gt; 저장소 공동 작업자 목록 표시

```sh
x cb repo collaborator ls --repo <owner>/<repo>
```

- **사용법**:

```sh
x cb repo collaborator|c ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | '&lt;소유자 경로&gt;/&lt;저장소 경로&gt;' |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--limit` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |
| `--csv` | csv 데이터 출력 |
| `--yml` | yml 데이터 출력 |


### x cb repo collaborator ll

터미널 테이블로 저장소 공동 작업자 표시


- **예시**:

터미널 테이블로 &lt;owner&gt;/&lt;repo&gt; 저장소 공동 작업자 목록 표시

```sh
x cb repo collaborator ll --repo <owner>/<repo>
```

- **사용법**:

```sh
x cb repo collaborator|c ll [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | '&lt;소유자 경로&gt;/&lt;저장소 경로&gt;' |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--limit` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |
| `--csv` | csv 데이터 출력 |
| `--yml` | yml 데이터 출력 |


### x cb repo collaborator add

저장소에 공동 작업자 추가


- **예시**:

&lt;user&gt; 를 &lt;org&gt;/&lt;repo&gt; 의 공동 작업자로 추가합니다. 권한은 push 입니다

```sh
x cb repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **사용법**:

```sh
x cb repo collaborator|c add <#1> <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 경로 |
| `#n` |  |


### x cb repo collaborator edit

저장소 공동 작업자 권한 편집


- **사용법**:

```sh
x cb repo collaborator|c edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 경로 |


### x cb repo collaborator rm

저장소에서 공동 작업자 삭제


- **사용법**:

```sh
x cb repo collaborator|c rm <#1> <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 경로 |
| `#n` |  |


### x cb repo branch

저장소 브랜치 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x cb repo branch ls](#x-cb-repo-branch-ls) | 대화형 UI로 저장소 브랜치 표시 |
| [x cb repo branch ll](#x-cb-repo-branch-ll) | 터미널 테이블로 저장소 브랜치 표시 |
| [x cb repo branch info](#x-cb-repo-branch-info) | 브랜치 상세 정보 표시 |
| [x cb repo branch create](#x-cb-repo-branch-create) | 저장소 브랜치 생성 |
| [x cb repo branch default](#x-cb-repo-branch-default) | 저장소 기본 브랜치 설정 |


### x cb repo branch ls

대화형 UI로 저장소 브랜치 표시


- **예시**:

대화형 UI를 사용하여 x-cmd/x-cmd 저장소의 모든 브랜치를 나열

```sh
x cb repo branch ls -r x-cmd/x-cmd
```

- **사용법**:

```sh
x cb repo branch ls
```

### x cb repo branch ll

터미널 테이블로 저장소 브랜치 표시


- **예시**:

터미널 테이블을 사용하여 x-cmd/x-cmd 저장소의 모든 브랜치를 나열

```sh
x cb repo branch ll -r x-cmd/x-cmd
```

- **사용법**:

```sh
x cb repo branch ll
```

### x cb repo branch info

브랜치 상세 정보 표시


- **예시**:

x-cmd/x-cmd 저장소의 main 브랜치 상세 정보 표시

```sh
x cb repo branch info --repo x-cmd/x-cmd main
```

- **사용법**:

```sh
x cb repo branch info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 브랜치 이름 |


### x cb repo branch create

저장소 브랜치 생성


- **사용법**:

```sh
x cb repo branch create
```

### x cb repo branch default

저장소 기본 브랜치 설정


- **사용법**:

```sh
x cb repo branch default <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 브랜치 이름 |


### x cb repo pr

저장소 풀 리퀘스트 관리


- **예시**:

상태가 열린 풀 리퀘스트 목록 표시

```sh
x cb repo pr ls --state open --repo <owner/repo>
```

"The bug is fixed" 라는 제목으로 x-cmd/x-cmd 저장소에 풀 리퀘스트를 만들었습니다

```sh
x cb repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x cb repo pr ls](#x-cb-repo-pr-ls) | 풀 리퀘스트 목록 |
| [x cb repo pr create](#x-cb-repo-pr-create) | 풀 리퀘스트 생성 |
| [x cb repo pr edit](#x-cb-repo-pr-edit) | 풀 리퀘스트 편집 |
| [x cb repo pr info](#x-cb-repo-pr-info) | 풀 리퀘스트 정보 표시 |
| [x cb repo pr merge](#x-cb-repo-pr-merge) | 풀 리퀘스트 병합 |
| [x cb repo pr view](#x-cb-repo-pr-view) | 브라우저로 pull request 열기 |


### x cb repo pr ls

풀 리퀘스트 목록


- **예시**:

상태가 열린 풀 리퀘스트 목록

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **사용법**:

```sh
x cb repo pr ls [OPTIONS] [FLAGS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | 상태별로 pull request 필터링 |
| `--sort` &lt;way&gt; |  | pull request 정렬 |
| `--labels` &lt;labels&gt; |  | issue 라벨 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;소유자 경로&gt;/&lt;저장소 경로&gt; |
| `--milestone` &lt;id&gt; | 마일스톤 번호 |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--limit` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |
| `--csv` | csv 데이터 출력 |
| `--yml` | yml 데이터 출력 |


### x cb repo pr create

풀 리퀘스트 생성


- **예시**:

x-cmd/x-cmd 저장소에 제목이 "The bug is fixed"인 풀 리퀘스트를 생성했습니다

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **사용법**:

```sh
x cb repo pr create [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;소유자 경로&gt;/&lt;저장소 경로&gt; |
| `--title` &lt;title&gt; | 풀 리퀘스트 제목 |
| `--head` &lt;branch&gt; | 소스 브랜치 |
| `--base` &lt;branch&gt; | 대상 브랜치 |
| `--body` &lt;content&gt; | 풀 리퀘스트 내용 |
| `--due_date` &lt;timestamp&gt; | 마감일 |
| `--assignee` &lt;assignee&gt; | 이 풀 리퀘스트를 담당하는 사용자 |
| `--assignees` &lt;array&gt; | 이 풀 리퀘스트를 담당하는 사용자 |
| `--milestone` &lt;id&gt; | 마일스톤 번호 |
| `--labels` &lt;labels&gt; | 라벨 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x cb repo pr edit

풀 리퀘스트 편집


- **사용법**:

```sh
x cb repo pr edit|ed [OPTIONS] [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | 풀 리퀘스트 상태 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;소유자 경로&gt;/&lt;저장소 경로&gt; |
| `--title` &lt;title&gt; | 풀 리퀘스트 제목 |
| `--base` &lt;branch&gt; | 대상 브랜치 |
| `--body` &lt;content&gt; | 풀 리퀘스트 내용 |
| `--due_date` &lt;timestamp&gt; | 마감일 |
| `--unset_due_date` | 마감일 해제 |
| `--assignee` &lt;assignee&gt; | 이 풀 리퀘스트를 담당하는 사용자 |
| `--assignees` &lt;array&gt; | 이 풀 리퀘스트를 담당하는 사용자 |
| `--milestone` &lt;id&gt; | 마일스톤 번호 |
| `--labels` &lt;labels&gt; | 라벨 |
| `--allow_maintainer_edit` | 메인테이너 편집 허용 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x cb repo pr info

풀 리퀘스트 정보 표시


- **사용법**:

```sh
x cb repo pr info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


### x cb repo pr merge

풀 리퀘스트 병합


- **예시**:

&lt;owner/repo&gt;의 &lt;pr_number&gt;번 풀 리퀘스트를 스쿼시 병합

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **사용법**:

```sh
x cb repo pr merge [OPTIONS] [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--merge_method` &lt;merge_method&gt; |  | 병합 방식 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;소유자 경로&gt;/&lt;저장소 경로&gt; |
| `--MergeCommitID` &lt;string&gt; | 병합 커밋 ID |
| `--MergeMessageField` &lt;string&gt; | 병합 메시지 필드 |
| `--MergeTitleField` &lt;string&gt; | 병합 제목 필드 |
| `--head_commit_id` &lt;string&gt; | 헤드 커밋 ID |
| `--force_merge` | 병합 강제하기 |
| `--delete_branch_after_merge` | 병합 후 브랜치 삭제 |
| `--merge_when_checks_succeed` | 검사가 성공하면 병합 |


### x cb repo pr view

브라우저로 pull request 열기


- **사용법**:

```sh
x cb repo pr view <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


### x cb repo hook

저장소 웹훅 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x cb repo hook ls](#x-cb-repo-hook-ls) | 저장소 웹훅을 나열한다 |
| [x cb repo hook create](#x-cb-repo-hook-create) | 저장소 웹훅을 만든다 |
| [x cb repo hook edit](#x-cb-repo-hook-edit) | 저장소 웹훅 설정을 편집한다 |
| [x cb repo hook info](#x-cb-repo-hook-info) | 저장소 웹훅의 자세한 정보를 표시한다 |
| [x cb repo hook rm](#x-cb-repo-hook-rm) | 저장소 웹훅을 삭제한다 |


### x cb repo hook ls

저장소 웹훅을 나열한다


- **사용법**:

```sh
x cb repo hook ls
```

### x cb repo hook create

저장소 웹훅을 만든다


- **사용법**:

```sh
x cb repo hook create [OPTIONS] [FLAGS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--content_type` &lt;content_type&gt; |  | 요청 content_type |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;소유자 경로&gt;/&lt;저장소 경로&gt; |
| `--url` &lt;url&gt; | 페이로드가 전달되는 URL |
| `--type` &lt;type&gt; | 웹훅 유형 |
| `--events` &lt;events(separator ,)&gt; | 훅이 트리거되는 이벤트 |
| `--branch_filter` &lt;string&gt; | 브랜치 필터 |
| `--authorization_header` &lt;string&gt; | 인증 헤더 |
| `--active` | 웹훅이 트리거될 때 알림을 보낼지 여부를 결정합니다 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x cb repo hook edit

저장소 웹훅 설정을 편집한다


- **사용법**:

```sh
x cb repo hook edit|ed [OPTIONS] [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 웹훅 ID |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--content_type` &lt;content_type&gt; |  | 요청의 content_type |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;소유자 경로&gt;/&lt;저장소 경로&gt; |
| `--url` &lt;url&gt; | 페이로드가 전달될 URL |
| `--events` &lt;events(separator ,)&gt; | 후크가 트리거되는 이벤트 |
| `--branch_filter` &lt;string&gt; | 브랜치 필터 |
| `--authorization_header` &lt;string&gt; | 인증 헤더 |
| `--active` | 웹훅이 트리거될 때 알림을 보낼지 여부를 지정합니다 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x cb repo hook info

저장소 웹훅의 자세한 정보를 표시한다


- **사용법**:

```sh
x cb repo hook info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Webhook ID |


### x cb repo hook rm

저장소 웹훅을 삭제한다


- **사용법**:

```sh
x cb repo hook rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Webhook ID |


### x cb repo release

저장소 릴리스 관리


- **예시**:

x-cmd의 모든 릴리스 버전 표시

```sh
x cb repo release ls -r x-cmd/x-cmd
```

x-cmd/x-cmd 저장소의 v0.0.1 태그에 대한 릴리스 생성

```sh
x cb repo release create --repo x-cmd/x-cmd --tag v0.0.1
```

&lt;owner/repo&gt; 저장소에 &lt;file_path&gt; 파일을 &lt;releaese_id&gt; 릴리스 첨부 파일로 업로드

```sh
x cb repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x cb repo release ls](#x-cb-repo-release-ls) | 저장소 릴리스 목록 보기 |
| [x cb repo release create](#x-cb-repo-release-create) | 저장소 릴리스 생성 |
| [x cb repo release rm](#x-cb-repo-release-rm) | 저장소 릴리스 삭제 |
| [x cb repo release edit](#x-cb-repo-release-edit) | 릴리스 정보 수정 |
| [x cb repo release info](#x-cb-repo-release-info) | 저장소의 상세 정보 보기 |
| [x cb repo release latest](#x-cb-repo-release-latest) | 최신 릴리스 보기 |
| [x cb repo release attachment](#x-cb-repo-release-attachment) | 저장소 릴리스 첨부 파일 관리 |


### x cb repo release ls

저장소 릴리스 목록 보기


- **예시**:

x-cmd의 모든 릴리스 버전 보기

```sh
x cb repo release ls -r x-cmd/x-cmd
```

- **사용법**:

```sh
x cb repo release ls
```

### x cb repo release create

저장소 릴리스 생성


- **예시**:

v0.0.1 태그의 릴리스 생성

```sh
x cb repo release create -r x-cmd/x-cmd --tag v0.0.1
```

x-cmd/x-cmd의 main 브랜치에 이름이 v1.1.0이고 설명이 '# v1.1.0'인 릴리스 생성

```sh
x cb repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **사용법**:

```sh
x cb repo release create [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;스페이스 경로&gt;/&lt;저장소 경로&gt; |
| `--tag` &lt;tag_name&gt; | 태그 이름을 입력하세요 |
| `--name` &lt;release_name&gt; | 릴리스 이름 |
| `--body` &lt;release_desc&gt; | 릴리스 설명 |
| `--target_commitish` &lt;target_commitish&gt; | 릴리스 브랜치 |
| `--draft` | 초안인지 여부 |
| `--prerelease` | 사전 릴리스 버전인지 여부 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x cb repo release rm

저장소 릴리스 삭제


- **예시**:

x-cmd/x-cmd 저장소에서 ID가 &lt;release_id&gt;인 릴리스 삭제

```sh
x cb repo release rm -r x-cmd/x-cmd <release_id>
```

- **사용법**:

```sh
x cb repo release rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 릴리스 ID |


### x cb repo release edit

릴리스 정보 수정


- **예시**:

ID가 &lt;release_id&gt;인 릴리스를 프리릴리스 버전으로 수정

```sh
x cb repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **사용법**:

```sh
x cb repo release edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 릴리스 ID |


### x cb repo release info

저장소의 상세 정보 보기


- **예시**:

x-cmd/x-cmd 저장소에서 ID가 &lt;release_id&gt;인 릴리스의 정보 보기

```sh
x cb repo release info -r x-cmd/x-cmd <release_id>
```

- **사용법**:

```sh
x cb repo release info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 릴리스 ID |


### x cb repo release latest

최신 릴리스 보기


- **예시**:

x-cmd/x-cmd의 최신 릴리스 보기

```sh
x cb repo release latest -r x-cmd/x-cmd
```

- **사용법**:

```sh
x cb repo release latest
```

### x cb repo release attachment

저장소 릴리스 첨부 파일 관리


- **예시**:

&lt;owner/repo&gt; 저장소에서 ID가 &lt;releaese_id&gt;인 릴리스의 모든 첨부 리소스 보기

```sh
x cb repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

파일 &lt;file_path&gt;를 &lt;owner/repo&gt; 저장소의 &lt;releaese_id&gt; 릴리스 첨부 파일로 업로드

```sh
x cb repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

&lt;owner/repo&gt; 저장소에서 ID가 &lt;release_id&gt;인 릴리스의 모든 첨부 파일 다운로드

```sh
x cb repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x cb repo release attachment ls](#x-cb-repo-release-attachment-ls) | 저장소 릴리스 첨부 파일 보기 |
| [x cb repo release attachment info](#x-cb-repo-release-attachment-info) | 저장소 릴리스 첨부 파일 정보 가져오기 |
| [x cb repo release attachment upload](#x-cb-repo-release-attachment-upload) | 저장소 릴리스 첨부 파일 업로드 |
| [x cb repo release attachment edit](#x-cb-repo-release-attachment-edit) | 저장소 릴리스 첨부 파일 정보 수정 |
| [x cb repo release attachment rm](#x-cb-repo-release-attachment-rm) | 저장소 릴리스 첨부 파일 삭제 |
| [x cb repo release attachment download](#x-cb-repo-release-attachment-download) | 지정된 저장소 첨부 리소스 다운로드 |
| [x cb repo release attachment downloadall](#x-cb-repo-release-attachment-downloadall) | 지정된 릴리스의 모든 첨부 리소스 다운로드 |


### x cb repo release attachment ls

저장소 릴리스 첨부 파일 보기


- **예시**:

&lt;owner/repo&gt; 저장소에서 ID가 &lt;releaese_id&gt;인 릴리스의 모든 첨부 리소스 보기

```sh
x cb repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

- **사용법**:

```sh
x cb repo release attachment|asset ls
```

### x cb repo release attachment info

저장소 릴리스 첨부 파일 정보 가져오기


- **예시**:

&lt;owner/repo&gt; 저장소에서 ID가 &lt;attachment_id&gt;인 첨부 리소스의 정보 보기

```sh
x cb repo release attachment info --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **사용법**:

```sh
x cb repo release attachment|asset info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 첨부 파일 ID |


### x cb repo release attachment upload

저장소 릴리스 첨부 파일 업로드


- **예시**:

파일 &lt;file_path&gt;를 &lt;owner/repo&gt; 저장소의 &lt;releaese_id&gt; 릴리스 첨부 파일로 업로드

```sh
x cb repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **사용법**:

```sh
x cb repo release attachment|asset upload <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 업로드할 첨부 파일의 경로, stdin '-' |


### x cb repo release attachment edit

저장소 릴리스 첨부 파일 정보 수정


- **예시**:

&lt;owner/repo&gt; 저장소의 첨부 파일 이름 변경

```sh
x cb repo release attachment edit --repo <owner/repo> --release_id <releaese_id> --name <file_name> <attachment_id>
```

- **사용법**:

```sh
x cb repo release attachment|asset edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 첨부 ID |


### x cb repo release attachment rm

저장소 릴리스 첨부 파일 삭제


- **예시**:

&lt;owner/repo&gt; 저장소에서 ID가 &lt;attachment_id&gt;인 첨부 리소스 삭제

```sh
x cb repo release attachment rm --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **사용법**:

```sh
x cb repo release attachment|asset rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 첨부 파일 ID |


### x cb repo release attachment download

지정된 저장소 첨부 리소스 다운로드


- **예시**:

&lt;owner/repo&gt; 저장소에서 ID가 &lt;attachment_id&gt;인 첨부 리소스 다운로드

```sh
x cb repo release attachment download --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **사용법**:

```sh
x cb repo release attachment|asset download <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 첨부 파일 ID |


### x cb repo release attachment downloadall

지정된 릴리스의 모든 첨부 리소스 다운로드


- **예시**:

&lt;owner/repo&gt; 저장소에서 ID가 &lt;release_id&gt;인 릴리스의 모든 첨부 파일 다운로드

```sh
x cb repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **사용법**:

```sh
x cb repo release attachment|asset downloadall <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 릴리스 ID |
