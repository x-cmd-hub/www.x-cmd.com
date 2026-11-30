---
url: /ko/mod/gt/pr.md
---
# x gt pr

Pull Request 관리

## 예시

&lt;owner/repo&gt;의 열린 PR 목록 보기

```sh
x gt pr ls --repo <owner/repo>
```

리뷰와 테스트를 통과한 &lt;pr_number&gt;번 PR을 &lt;owner/repo&gt;에서 squash 병합하기

```sh
x gt pr assign review --repo <owner/repo> <pr_number>
x gt pr tester test --repo <owner/repo> <pr_number>
x gt pr merge --repo <owner/repo> --merge_method squash <pr_number>

```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gt pr set](#x-gt-pr-set) | 저장소 검토자 및 테스터 설정 |
| [x gt pr ls](#x-gt-pr-ls) | 풀 리퀘스트 목록 보기 |
| [x gt pr create](#x-gt-pr-create) | 풀 리퀘스트 만들기 |
| [x gt pr edit](#x-gt-pr-edit) | 풀 리퀘스트 수정 |
| [x gt pr info](#x-gt-pr-info) | 풀 리퀘스트 정보 보기 |
| [x gt pr log](#x-gt-pr-log) | 풀 리퀘스트 로그 목록 보기 |
| [x gt pr commit](#x-gt-pr-commit) | 풀 리퀘스트 커밋 메시지 목록 보기 |
| [x gt pr browse](#x-gt-pr-browse) | 브라우저에서 풀 리퀘스트 열기 |
| [x gt pr merge](#x-gt-pr-merge) | 풀 리퀘스트 병합 |
| [x gt pr assign](#x-gt-pr-assign) | 저장소 풀 리퀘스트 검토자 관리 |
| [x gt pr tester](#x-gt-pr-tester) | 저장소 풀 리퀘스트 테스터 관리 |


### x gt pr set

저장소 검토자 및 테스터 설정


- **예시**:

&lt;owner/repo&gt; 저장소의 검토자와 테스터로 x-foo와 x-bar를 설정하기

```sh
x gt repo pr set --repo <owner/repo> --assignees "x-foo,x-bar" --testers "x-foo,x-bar"
```

- **사용법**:

```sh
x gt pr set [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | 검토자 사용자 이름 목록 |
| `--testers` &lt;userlist(separator ,)&gt; | 테스터 사용자 이름 목록 |
| `--assignees_number` &lt;num&gt; | 검토자 수 |
| `--testers_number` &lt;num&gt; | 테스터 수 |
| `--json`, `-j` | JSON 원본 데이터 출력 |


### x gt pr ls

풀 리퀘스트 목록 보기


- **사용법**:

```sh
x gt pr ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--state` &lt;open,merged,closed,all&gt; | PR 상태 |
| `--head` &lt;branch&gt; | 출처 브랜치 |
| `--base` &lt;branch&gt; | 대상 브랜치 |
| `--since` &lt;ISO 8601&gt; | 업데이트된 날짜부터 |
| `--sort` &lt;created,updated...&gt; | 정렬 방식 |
| `--direction` &lt;desc,asc&gt; | 정렬 방향 |
| `--milestone_number` &lt;id&gt; | 마일스톤 ID |
| `--labels` &lt;labels(separator ,)&gt; | 라벨로 필터링 |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | JSON 원본 데이터 출력 |
| `--csv` | CSV 원본 데이터 출력 |
| `--yml` | YML 원본 데이터 출력 |


### x gt pr create

풀 리퀘스트 만들기


- **사용법**:

```sh
x gt pr create [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--title` &lt;title&gt; | 풀 리퀘스트 제목 |
| `--head` &lt;branch&gt; | 출처 브랜치 |
| `--base` &lt;branch&gt; | 대상 브랜치 |
| `--body` &lt;content&gt; | 풀 리퀘스트 내용 |
| `--milestone_number` &lt;id&gt; | 마일스톤 ID |
| `--labels` &lt;labels(separator ,)&gt; | 라벨 |
| `--issue` &lt;issue_id&gt; | 연관 issue ID |
| `--assignees` &lt;userlist(separator ,)&gt; | 검토자 사용자 이름 목록 |
| `--testers` &lt;userlist(separator ,)&gt; | 테스터 사용자 이름 목록 |
| `--assignees_number` &lt;num&gt; | 검토자 수 |
| `--testers_number` &lt;num&gt; | 테스터 수 |
| `--close_related_issue` | 병합 후 연관 issue 닫기 |
| `--prune_source_branch` | 병합 후 소스 브랜치 삭제 |
| `--draft` | PR을 초안으로 설정 |
| `--squash` | squash 병합으로 PR 병합하기 |
| `--json`, `-j` | JSON 원본 데이터 출력 |


### x gt pr edit

풀 리퀘스트 수정


- **사용법**:

```sh
x gt pr edit|ed [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--state` &lt;open,closed&gt; | 풀 리퀘스트 상태 |
| `--title` &lt;title&gt; | 풀 리퀘스트 제목 |
| `--body` &lt;content&gt; | 풀 리퀘스트 내용 |
| `--milestone_number` &lt;id&gt; | 마일스톤 ID |
| `--labels` &lt;labels(separator ,)&gt; | 라벨 |
| `--assignees_number` &lt;num&gt; | 검토자 수 |
| `--testers_number` &lt;num&gt; | 테스터 수 |
| `--draft` | PR을 초안으로 설정 |
| `--squash` | squash 병합으로 PR 병합하기 |
| `--json`, `-j` | JSON 원본 데이터 출력 |


### x gt pr info

풀 리퀘스트 정보 보기


- **사용법**:

```sh
x gt pr info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


### x gt pr log

풀 리퀘스트 로그 목록 보기


- **사용법**:

```sh
x gt pr log <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


### x gt pr commit

풀 리퀘스트 커밋 메시지 목록 보기


- **사용법**:

```sh
x gt pr commit <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


### x gt pr browse

브라우저에서 풀 리퀘스트 열기


- **사용법**:

```sh
x gt pr browse|b <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


### x gt pr merge

풀 리퀘스트 병합


- **사용법**:

```sh
x gt pr merge [FLAGS] <#1>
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
| `--json`, `-j` | JSON 원본 데이터 출력 |


### x gt pr assign

저장소 풀 리퀘스트 검토자 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gt pr assign add](#x-gt-pr-assign-add) | 검토자 추가 |
| [x gt pr assign rm](#x-gt-pr-assign-rm) | 검토자 제거 |
| [x gt pr assign reset](#x-gt-pr-assign-reset) | 검토자 초기화 |
| [x gt pr assign review](#x-gt-pr-assign-review) | 검토자 통과 처리 |


### x gt pr assign add

검토자 추가


- **사용법**:

```sh
x gt pr assign add <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


### x gt pr assign rm

검토자 제거


- **사용법**:

```sh
x gt pr assign rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


### x gt pr assign reset

검토자 초기화


- **사용법**:

```sh
x gt pr assign reset <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


### x gt pr assign review

검토자 통과 처리


- **사용법**:

```sh
x gt pr assign review <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


### x gt pr tester

저장소 풀 리퀘스트 테스터 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gt pr tester add](#x-gt-pr-tester-add) | 테스터 추가 |
| [x gt pr tester rm](#x-gt-pr-tester-rm) | 테스터 제거 |
| [x gt pr tester reset](#x-gt-pr-tester-reset) | 테스터 초기화 |
| [x gt pr tester test](#x-gt-pr-tester-test) | 테스트 통과 처리 |


### x gt pr tester add

테스터 추가


- **사용법**:

```sh
x gt pr tester add <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


### x gt pr tester rm

테스터 제거


- **사용법**:

```sh
x gt pr tester rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


### x gt pr tester reset

테스터 초기화


- **사용법**:

```sh
x gt pr tester reset <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


### x gt pr tester test

테스트 통과 처리


- **사용법**:

```sh
x gt pr tester test <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |
