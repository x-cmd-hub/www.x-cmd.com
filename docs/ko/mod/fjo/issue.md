---
url: /ko/mod/fjo/issue.md
---
# x fjo issue

저장소 이슈 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x fjo issue ls](#x-fjo-issue-ls) | 저장소 issue 목록 |
| [x fjo issue create](#x-fjo-issue-create) | issue 생성 |
| [x fjo issue edit](#x-fjo-issue-edit) | issue 편집 |
| [x fjo issue close](#x-fjo-issue-close) | issue 닫기 |
| [x fjo issue reopen](#x-fjo-issue-reopen) | issue 다시 열기 |


### x fjo issue ls

저장소 issue 목록


- **예시**:

x-cmd/x-cmd 저장소에서 "bug" 라벨이 있는 닫힌 issue 보기

```sh
x fjo issue ls --labels bug --state closed -r x-cmd/x-cmd
```

- **사용법**:

```sh
x fjo issue ls
```

### x fjo issue create

issue 생성


- **예시**:

ollama/ollama 저장소에 제목이 "A new bug"이고 내용이 "it is a new bug"인 issue 생성

```sh
x fjo issue create -r ollama/ollama --title "A new bug" --body "it is a new bug"
```

- **사용법**:

```sh
x fjo issue create
```

### x fjo issue edit

issue 편집


- **사용법**:

```sh
x fjo issue edit|ed [OPTIONS] [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 이슈를 식별하는 번호 |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | 이슈 상태 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;소유자 경로&gt;/&lt;저장소 경로&gt; |
| `--title` &lt;string&gt; | 이슈 제목 |
| `--ref` &lt;base&gt; | 기본 브랜치 이름 또는 .sha=&lt;ref_SHA&gt; |
| `--body` &lt;string&gt; | 이슈 내용 |
| `--assignees` &lt;Array&gt; | 이 풀 리퀘스트를 담당하는 사용자 |
| `--milestone` &lt;id&gt; | 마일스톤 번호 |
| `--due_date` &lt;timestamp&gt; | 마감일 |
| `--unset_due_date` | 마감일 해제 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x fjo issue close

issue 닫기


- **예시**:

ID가 20인 issue를 닫기.

```sh
x fjo issue close -r x-cmd/x-cmd 20
```

- **사용법**:

```sh
x fjo issue close <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Issue를 식별하는 번호 |


### x fjo issue reopen

issue 다시 열기


- **예시**:

x-cmd/x-cmd 저장소에서 ID가 20인 issue 다시 열기

```sh
x fjo issue reopen -r x-cmd/x-cmd 20
```

- **사용법**:

```sh
x fjo issue reopen <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Issue를 식별하는 번호 |
