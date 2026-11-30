---
url: /ko/mod/fjo/pr.md
---
# x fjo pr

저장소 풀 리퀘스트 관리

## 예시

상태가 열린 풀 리퀘스트 나열

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

제목 "The bug is fixed"으로 x-cmd/x-cmd 저장소에 풀 리퀘스트 생성

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x fjo pr ls](#x-fjo-pr-ls) | 풀 리퀘스트 목록 |
| [x fjo pr create](#x-fjo-pr-create) | 풀 리퀘스트 생성 |
| [x fjo pr edit](#x-fjo-pr-edit) | 풀 리퀘스트 편집 |
| [x fjo pr info](#x-fjo-pr-info) | 풀 리퀘스트 정보 표시 |
| [x fjo pr merge](#x-fjo-pr-merge) | 풀 리퀘스트 병합 |
| [x fjo pr view](#x-fjo-pr-view) | 브라우저로 pull request 열기 |


### x fjo pr ls

풀 리퀘스트 목록


- **예시**:

상태가 열린 풀 리퀘스트 목록

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **사용법**:

```sh
x fjo pr ls [OPTIONS] [FLAGS]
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


### x fjo pr create

풀 리퀘스트 생성


- **예시**:

x-cmd/x-cmd 저장소에 제목이 "The bug is fixed"인 풀 리퀘스트를 생성했습니다

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **사용법**:

```sh
x fjo pr create [FLAGS]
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


### x fjo pr edit

풀 리퀘스트 편집


- **사용법**:

```sh
x fjo pr edit|ed [OPTIONS] [FLAGS] <#1>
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


### x fjo pr info

풀 리퀘스트 정보 표시


- **사용법**:

```sh
x fjo pr info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


### x fjo pr merge

풀 리퀘스트 병합


- **예시**:

&lt;owner/repo&gt;의 &lt;pr_number&gt;번 풀 리퀘스트를 스쿼시 병합

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **사용법**:

```sh
x fjo pr merge [OPTIONS] [FLAGS] <#1>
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


### x fjo pr view

브라우저로 pull request 열기


- **사용법**:

```sh
x fjo pr view <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |
