---
url: /ko/mod/gt/repo-pr.md
---
# x gt repo pr

저장소 풀 리퀘스트 관리

## 예시

&lt;owner/repo&gt; 의 열린 상태 PR 목록

```sh
x gt repo pr ls --repo <owner/repo>
```

검토 통과, 테스트 통과, &lt;owner/repo&gt; 의 PR &lt;pr_number&gt; 를 스쿼시 병합

```sh
x gt repo pr assign review --repo <owner/repo> <pr_number>
x gt repo pr tester test --repo <owner/repo> <pr_number>
x gt repo pr merge --repo <owner/repo> --merge_method squash <pr_number>

```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gt repo pr set](#x-gt-repo-pr-set) | 저장소 검토자와 테스터 설정 |
| [x gt repo pr ls](#x-gt-repo-pr-ls) | 풀 리퀘스트 목록 |
| [x gt repo pr create](#x-gt-repo-pr-create) | 풀 리퀘스트 생성 |
| [x gt repo pr edit](#x-gt-repo-pr-edit) | 풀 리퀘스트 수정 |
| [x gt repo pr info](#x-gt-repo-pr-info) | 풀 리퀘스트 정보 표시 |
| [x gt repo pr log](#x-gt-repo-pr-log) | 풀 리퀘스트 로그 목록 |
| [x gt repo pr commit](#x-gt-repo-pr-commit) | 풀 리퀘스트 커밋 메시지 목록 |
| [x gt repo pr web](#x-gt-repo-pr-web) | 풀 리퀘스트를 브라우저에서 열기 |
| [x gt repo pr merge](#x-gt-repo-pr-merge) | 풀 리퀘스트 병합 |
| [x gt repo pr assign](#x-gt-repo-pr-assign) | 저장소 풀 리퀘스트 검토자 관리 |
| [x gt repo pr tester](#x-gt-repo-pr-tester) | 저장소 풀 리퀘스트 테스터 관리 |


### x gt repo pr set

저장소 검토자와 테스터 설정


- **예시**:

저장소 &lt;owner/repo&gt;의 검토자와 테스터로 x-foo와 x-bar를 설정합니다

```sh
x gt repo pr set --repo <owner/repo> --assignees "x-foo,x-bar" --testers "x-foo,x-bar"
```

- **사용법**:

```sh
x gt repo pr set [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | 검토자 사용자 이름 목록 |
| `--testers` &lt;userlist(separator ,)&gt; | 테스터 사용자 이름 목록 |
| `--assignees_number` &lt;num&gt; | 검토자 수 |
| `--testers_number` &lt;num&gt; | 테스터 수 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo pr ls

풀 리퀘스트 목록


- **사용법**:

```sh
x gt repo pr ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--state` &lt;open,merged,closed,all&gt; | 풀 리퀘스트 상태 |
| `--head` &lt;branch&gt; | 소스 브랜치 |
| `--base` &lt;branch&gt; | 대상 브랜치 |
| `--since` &lt;ISO 8601&gt; | 업데이트 기준 날짜 |
| `--sort` &lt;created,updated...&gt; | 정렬 방식 |
| `--direction` &lt;desc,asc&gt; | 정렬 방향 |
| `--milestone_number` &lt;id&gt; | 마일스톤 ID |
| `--labels` &lt;labels(separator ,)&gt; | 라벨로 필터링 |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo pr create

풀 리퀘스트 생성


- **사용법**:

```sh
x gt repo pr create [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--title` &lt;title&gt; | 풀 리퀘스트 제목 |
| `--head` &lt;branch&gt; | 소스 브랜치 |
| `--base` &lt;branch&gt; | 대상 브랜치 |
| `--body` &lt;content&gt; | 풀 리퀘스트 내용 |
| `--milestone_number` &lt;id&gt; | 마일스톤 ID |
| `--labels` &lt;labels(separator ,)&gt; | 라벨 |
| `--issue` &lt;issue_id&gt; | 관련 이슈 ID |
| `--assignees` &lt;userlist(separator ,)&gt; | 검토자 사용자 이름 목록 |
| `--testers` &lt;userlist(separator ,)&gt; | 테스터 사용자 이름 목록 |
| `--assignees_number` &lt;num&gt; | 검토자 수 |
| `--testers_number` &lt;num&gt; | 테스터 수 |
| `--close_related_issue` | 병합 후 관련 이슈 닫기 |
| `--prune_source_branch` | 병합 후 소스 브랜치 삭제 |
| `--draft` | PR 을 초안으로 설정 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo pr edit

풀 리퀘스트 수정


- **사용법**:

```sh
x gt repo pr edit|ed [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--state` &lt;open,closed&gt; | PR 상태 |
| `--title` &lt;title&gt; | 풀 리퀘스트 제목 |
| `--body` &lt;content&gt; | 풀 리퀘스트 내용 |
| `--milestone_number` &lt;id&gt; | 마일스톤 ID |
| `--labels` &lt;labels(separator ,)&gt; | 라벨 |
| `--assignees_number` &lt;num&gt; | 검토자 수 |
| `--testers_number` &lt;num&gt; | 테스터 수 |
| `--draft` | PR 을 초안으로 설정 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo pr info

풀 리퀘스트 정보 표시


- **사용법**:

```sh
x gt repo pr info [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo pr log

풀 리퀘스트 로그 목록


- **사용법**:

```sh
x gt repo pr log [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--sort` &lt;desc,asc...&gt; | 정렬 방식 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo pr commit

풀 리퀘스트 커밋 메시지 목록


- **사용법**:

```sh
x gt repo pr commit [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 원본 JSON 데이터 출력 |
| `--csv` | csv 데이터 출력 |
| `--yml` | yml 데이터 출력 |


### x gt repo pr web

풀 리퀘스트를 브라우저에서 열기


- **사용법**:

```sh
x gt repo pr web [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gt repo pr merge

풀 리퀘스트 병합


- **사용법**:

```sh
x gt repo pr merge [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--merge_method` &lt;merge,squash,rebase&gt; | 병합 방식 |
| `--title` &lt;merge_title&gt; | 병합 제목 |
| `--description` &lt;desc&gt; | 병합 설명 |
| `--prune_source_branch` | 소스 브랜치 삭제 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo pr assign

저장소 풀 리퀘스트 검토자 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gt repo pr assign add](#x-gt-repo-pr-assign-add) | 검토자 추가 |
| [x gt repo pr assign rm](#x-gt-repo-pr-assign-rm) | 검토자 제거 |
| [x gt repo pr assign reset](#x-gt-repo-pr-assign-reset) | 검토자 초기화 |
| [x gt repo pr assign review](#x-gt-repo-pr-assign-review) | 검토자 승인 처리 |


### x gt repo pr assign add

검토자 추가


- **사용법**:

```sh
x gt repo pr assign add [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | 검토자 사용자 이름 목록 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo pr assign rm

검토자 제거


- **사용법**:

```sh
x gt repo pr assign rm [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | 검토자 사용자 이름 목록 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo pr assign reset

검토자 초기화


- **사용법**:

```sh
x gt repo pr assign reset [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--reset_all` | 모든 검토자 초기화 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo pr assign review

검토자 승인 처리


- **사용법**:

```sh
x gt repo pr assign review [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--force` | 강제 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo pr tester

저장소 풀 리퀘스트 테스터 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gt repo pr tester add](#x-gt-repo-pr-tester-add) | 테스터 추가 |
| [x gt repo pr tester rm](#x-gt-repo-pr-tester-rm) | 테스터 제거 |
| [x gt repo pr tester reset](#x-gt-repo-pr-tester-reset) | 테스터 초기화 |
| [x gt repo pr tester test](#x-gt-repo-pr-tester-test) | 테스트 승인 처리 |


### x gt repo pr tester add

테스터 추가


- **사용법**:

```sh
x gt repo pr tester add [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--testers` &lt;userlist(separator ,)&gt; | 테스터 사용자 이름 목록 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo pr tester rm

테스터 제거


- **사용법**:

```sh
x gt repo pr tester rm [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--testers` &lt;userlist(separator ,)&gt; | 테스터 사용자 이름 목록 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo pr tester reset

테스터 초기화


- **사용법**:

```sh
x gt repo pr tester reset [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--reset_all` | 모든 테스터 초기화 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo pr tester test

테스트 승인 처리


- **사용법**:

```sh
x gt repo pr tester test [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--force` | 강제 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |
