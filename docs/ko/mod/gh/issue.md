---
url: /ko/mod/gh/issue.md
---
# x gh issue

저장소 issue 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gh issue ls](#x-gh-issue-ls) | 저장소의 issue 목록 보기 |
| [x gh issue close](#x-gh-issue-close) | issue 닫기 |
| [x gh issue create](#x-gh-issue-create) | issue 만들기 |
| [x gh issue edit](#x-gh-issue-edit) | issue 편집 |
| [x gh issue reopen](#x-gh-issue-reopen) | issue 다시 열기 |


### x gh issue ls

저장소의 issue 목록 보기


- **예시**:

x-cmd/x-cmd 저장소에서 "bug" 레이블이 있는 종료된 issue 보기

```sh
x gh issue ls --labels bug --state closed  -r x-cmd/x-cmd
```

- **사용법**:

```sh
x gh issue ls
```

### x gh issue close

issue 닫기


- **예시**:

ID가 20인 issue 닫기.

```sh
x gh issue reopen -r x-cmd/x-cmd 20
```

- **사용법**:

```sh
x gh issue close <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | issue를 식별하는 번호 |


### x gh issue create

issue 만들기


- **예시**:

x-cmd/x-cmd 저장소에 제목 "A new bug", 내용 "it is a new bug", 레이블 "bug"인 issue를 생성했다

```sh
x gh issue create -r ollama/ollama --title "A new bug" --body "it is a new bug" --labels bug
```

- **사용법**:

```sh
x gh issue create
```

### x gh issue edit

issue 편집


- **사용법**:

```sh
x gh issue edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | issue를 식별하는 번호 |


### x gh issue reopen

issue 다시 열기


- **예시**:

x-cmd/x-cmd 저장소에서 ID 20인 issue 다시 열기

```sh
x gh issue reopen -r x-cmd/x-cmd 20
```

- **사용법**:

```sh
x gh issue reopen <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | issue를 식별하는 번호 |
