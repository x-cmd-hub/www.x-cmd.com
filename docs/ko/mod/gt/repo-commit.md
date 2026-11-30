---
url: /ko/mod/gt/repo-commit.md
---
# x gt repo commit

저장소 커밋 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gt repo commit ls](#x-gt-repo-commit-ls) | 저장소의 모든 커밋 정보 목록 |
| [x gt repo commit info](#x-gt-repo-commit-info) | 커밋 상세 정보 표시 |
| [x gt repo commit diff](#x-gt-repo-commit-diff) | 커밋 간 차이 표시 |


### x gt repo commit ls

저장소의 모든 커밋 정보 목록


- **사용법**:

```sh
x gt repo commit ls [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 기준 커밋 SHA 또는 브랜치 이름 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `-p`, `--path` &lt;filer_path&gt; | 저장소 파일 경로로 필터링 |
| `--author` &lt;user&#124;email&gt; | 사용자 이메일 또는 사용자 이름으로 필터링 |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo commit info

커밋 상세 정보 표시


- **사용법**:

```sh
x gt repo commit info [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 기준 커밋 SHA 또는 브랜치 이름 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo commit diff

커밋 간 차이 표시


- **사용법**:

```sh
x gt repo commit diff [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--base` &lt;branch&#124;commit SHA&gt; | 기준 커밋 SHA 또는 브랜치 이름 |
| `--head` &lt;branch&#124;commit SHA&gt; | 대상 커밋 SHA 또는 브랜치 이름 |
