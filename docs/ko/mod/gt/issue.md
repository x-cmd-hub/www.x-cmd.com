---
url: /ko/mod/gt/issue.md
---
# x gt issue

Issue 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gt issue ls](#x-gt-issue-ls) | issue 목록 |
| [x gt issue info](#x-gt-issue-info) | issue 정보 가져오기 |
| [x gt issue create](#x-gt-issue-create) | issue 생성 |
| [x gt issue edit](#x-gt-issue-edit) | issue 편집 |


### x gt issue ls

소유자별 issue 목록



`x gt issue ls` 는 편리하게 사용하기 위한 다중 명령 통합 문법입니다
* `x gt user issue`
* `x gt repo issue ls`
* `x gt enterprise issue ls`

더 많은 제어 옵션이 필요하거나 스크립트에서 사용하려면 해당 명령을 사용하세요


- **예시**:

현재 사용자의 issue 목록

```sh
x gt issue ls
```

&lt;owner/repo&gt; 저장소의 issue 목록

```sh
x gt issue ls <owner/repo>
```

&lt;enterprise_address&gt; 기업의 issue 목록

```sh
x gt issue ls <enterprise_address>
```

- **사용법**:

```sh
x gt issue ls [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 소유자 경로(enterprise&#124;owner/repo)[선택 사항: 현재 사용자 사용] |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--direction` &lt;asc,desc&gt; | 정렬 방향 |
| `--state` &lt;open,progressing,closed,rejected&gt; | issue 상태 |
| `--labels` &lt;label(separator ,)&gt; | 라벨 필터 |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gt issue info

issue 정보 가져오기



`x gt issue info` 는 편리하게 사용하기 위한 다중 명령 통합 문법입니다
* `x gt repo issue info`
* `x gt enterprise issue info`

더 많은 제어 옵션이 필요하거나 스크립트에서 사용하려면 해당 명령을 사용하세요


- **예시**:

&lt;owner&gt;/&lt;repo&gt; 저장소에서 &lt;issue_number&gt; issue 정보 가져오기

```sh
x gt issue info --owner <owner>/<repo> <issue_number>
```

&lt;owner&gt;/&lt;repo&gt; 저장소에서 &lt;issue_number&gt; issue 정보 가져오기

```sh
x gt issue info <owner>/<repo>/<issue_number>
```

&lt;enterprise_address&gt; 기업에서 &lt;issue_number&gt; issue 정보 가져오기

```sh
x gt issue info --owner <enterprise_address> <issue_number>
```

&lt;enterprise_address&gt; 기업에서 &lt;issue_number&gt; issue 정보 가져오기

```sh
x gt issue info <enterprise_address>/<issue_number>
```

- **사용법**:

```sh
x gt issue info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | issue 번호(대소문자를 구분하며 # 없이 입력) |


### x gt issue create

issue 생성


- **사용법**:

```sh
x gt issue create [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--owner` &lt;path&gt; | 소유자 이름 지정 (enterprise,ownerPath/RepoPath) |
| `--title` &lt;title&gt; | issue 제목 |
| `--body` &lt;str&gt; | issue 설명 (markdown 지원) |
| `--type` &lt;issue_type&gt; | 사용자 지정 issue 유형(기업 기본값은 "작업") |
| `--assignee` &lt;user_login&gt; | issue 담당자 |
| `--collaborators` &lt;user_login(separator ,)&gt; | issue 공동 작업자 |
| `--milestone` &lt;id&gt; | 마일스톤 ID |
| `--labels` &lt;label(separator ,)&gt; | issue 라벨 |
| `--program` &lt;id&gt; | 프로젝트 ID |
| `--security` | issue 를 비공개로 표시 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gt issue edit

issue 편집


- **예시**:

&lt;enterprise_address&gt; 기업의 &lt;issue_number&gt; issue 상태를 진행 중으로 변경

```sh
x gt issue edit --owner <enterprise_address> --state progressing <issue_number>
```

- **사용법**:

```sh
x gt issue edit|ed [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | issue 번호(대소문자를 구분하며 # 없이 입력) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--owner` &lt;path&gt; | 소유자 이름 지정 (enterprise,ownerPath/RepoPath) |
| `--state` &lt;open,progressing,closed&gt; | issue 상태 |
| `--title` &lt;title&gt; | issue 제목 |
| `--body` &lt;str&gt; | issue 설명 (markdown 지원) |
| `--type` &lt;issue_type&gt; | 사용자 지정 issue 유형(기업 기본값은 "작업") |
| `--assignee` &lt;user_login&gt; | issue 담당자 |
| `--collaborators` &lt;user_login(separator ,)&gt; | issue 공동 작업자 |
| `--milestone` &lt;id&gt; | 마일스톤 ID |
| `--labels` &lt;label(separator ,)&gt; | issue 라벨 |
| `--program` &lt;id&gt; | 프로젝트 ID |
| `--security` | issue 를 비공개로 표시 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |
