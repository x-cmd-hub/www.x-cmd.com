---
url: /ko/mod/cb/issue.md
---
# x cb issue

저장소 이슈 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x cb issue ls](#x-cb-issue-ls) | 저장소 issue 목록 보기 |
| [x cb issue create](#x-cb-issue-create) | issue 생성 |
| [x cb issue edit](#x-cb-issue-edit) | issue 편집 |
| [x cb issue close](#x-cb-issue-close) | issue 닫기 |
| [x cb issue reopen](#x-cb-issue-reopen) | issue 다시 열기 |


### x cb issue ls

저장소 issue 목록 보기


- **예시**:

x-cmd/x-cmd 저장소에서 "bug" 라벨이 있는 닫힌 issue 보기

```sh
x cb issue ls --labels bug --state closed -r x-cmd/x-cmd
```

- **사용법**:

```sh
x cb issue ls
```

### x cb issue create

issue 생성


- **예시**:

ollama/ollama 저장소에 제목이 "A new bug"이고 내용이 "it is a new bug"인 issue 생성

```sh
x cb issue create -r ollama/ollama --title "A new bug" --body "it is a new bug"
```

- **사용법**:

```sh
x cb issue create
```

### x cb issue edit

issue 편집


- **사용법**:

```sh
x cb issue edit|ed [OPTIONS] [FLAGS] <#1>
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


### x cb issue close

issue 닫기


- **예시**:

ID 20인 issue를 닫는다.

```sh
x cb issue close -r x-cmd/x-cmd 20
```

- **사용법**:

```sh
x cb issue close <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Issue를 식별하는 번호 |


### x cb issue reopen

issue 다시 열기


- **예시**:

x-cmd/x-cmd 저장소에서 ID 20인 issue를 다시 연다

```sh
x cb issue reopen -r x-cmd/x-cmd 20
```

- **사용법**:

```sh
x cb issue reopen <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | Issue를 식별하는 번호 |
