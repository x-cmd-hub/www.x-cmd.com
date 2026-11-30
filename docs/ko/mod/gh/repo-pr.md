---
url: /ko/mod/gh/repo-pr.md
---
# x gh repo pr

저장소 풀 리퀘스트 관리

## 예시

&lt;owner/repo&gt; 에서 상태가 열린 PR 나열

```sh
x gh repo pr ls --repo <owner/repo>
```

&lt;owner/repo&gt; 의 PR &lt;pr_number&gt; 를 squash 병합

```sh
x gh repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gh repo pr ls](#x-gh-repo-pr-ls) | 풀 리퀘스트 나열 |
| [x gh repo pr merge](#x-gh-repo-pr-merge) | 풀 리퀘스트 병합 |
| [x gh repo pr create](#x-gh-repo-pr-create) | 풀 리퀘스트 생성 |
| [x gh repo pr edit](#x-gh-repo-pr-edit) | 풀 리퀘스트 수정 |
| [x gh repo pr info](#x-gh-repo-pr-info) | 풀 리퀘스트 정보 표시 |


### x gh repo pr ls

풀 리퀘스트 나열


- **예시**:

상태가 열린 pull request 나열

```sh
x gh repo pr ls --repo <owner/repo>
```

- **사용법**:

```sh
x gh repo pr ls
```

### x gh repo pr merge

풀 리퀘스트 병합


- **예시**:

&lt;owner/repo&gt; 의 PR &lt;pr_number&gt; 를 squash 병합

```sh
x gh repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **사용법**:

```sh
x gh repo pr merge <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


### x gh repo pr create

풀 리퀘스트 생성


- **사용법**:

```sh
x gh repo pr create
```

### x gh repo pr edit

풀 리퀘스트 수정


- **사용법**:

```sh
x gh repo pr edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |


### x gh repo pr info

풀 리퀘스트 정보 표시


- **사용법**:

```sh
x gh repo pr info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | PR 번호 |
