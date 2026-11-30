---
url: /ko/mod/gh/pr.md
---
# x gh pr

저장소 pull request 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gh pr ls](#x-gh-pr-ls) | 풀 리퀘스트 목록 |
| [x gh pr merge](#x-gh-pr-merge) | 풀 리퀘스트 병합 |
| [x gh pr create](#x-gh-pr-create) | 풀 리퀘스트 생성 |
| [x gh pr edit](#x-gh-pr-edit) | 풀 리퀘스트 수정 |
| [x gh pr info](#x-gh-pr-info) | 풀 리퀘스트 정보 표시 |


### x gh pr ls

풀 리퀘스트 목록


- **예시**:

ollama/ollama 저장소의 열린 상태 PR 목록

```sh
x gh pr ls --repo ollama/ollama
```

ollama/ollama 저장소의 닫힌 상태 PR 목록

```sh
x gh pr ls --state closed --repo ollama/ollama
```

- **사용법**:

```sh
x gh pr ls
```

### x gh pr merge

풀 리퀘스트 병합


- **예시**:

`x-cmd/x-cmd` 저장소의 ID 1 풀 리퀘스트를 squash 병합하기

```sh
x gh pr merge --repo x-cmd/x-cmd --merge_method squash 1
```

- **사용법**:

```sh
x gh pr merge <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


### x gh pr create

풀 리퀘스트 생성


- **예시**:

`main` 브랜치로 `my_branch`에서 제목 "fix bug", 설명 "fix a bug"인 새 PR을 x-cmd-pkg/x-cmd-pkg 저장소에 생성합니다.

```sh
x gh pr create --repo x-cmd-pkg/x-cmd-pkg --title "fix bug" --base main --body "fix a bug"  --head my_branch
```

- **사용법**:

```sh
x gh pr create
```

### x gh pr edit

풀 리퀘스트 수정


- **예시**:

번호가 1인 풀 리퀘스트의 제목을 "fix bug" (으)로 변경합니다

```sh
x gh pr create --repo x-cmd-pkg/x-cmd-pkg --title "fix bug" 1
```

- **사용법**:

```sh
x gh pr edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


### x gh pr info

풀 리퀘스트 정보 표시


- **예시**:

ollama/ollama 저장소의 번호 1 풀 리퀘스트를 확인합니다

```sh
x gh pr info --repo ollama/ollama 1
```

- **사용법**:

```sh
x gh pr info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |
