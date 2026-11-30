---
url: /ko/mod/gt/repo-branch.md
---
# x gt repo branch

저장소 브랜치 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gt repo branch ls](#x-gt-repo-branch-ls) | 저장소 브랜치 목록 |
| [x gt repo branch info](#x-gt-repo-branch-info) | 브랜치 상세 정보 표시 |
| [x gt repo branch create](#x-gt-repo-branch-create) | 저장소 브랜치 생성 |
| [x gt repo branch default](#x-gt-repo-branch-default) | 저장소 기본 브랜치 설정 |
| [x gt repo branch protection](#x-gt-repo-branch-protection) | 저장소 보호 브랜치 관리 |


### x gt repo branch ls

저장소 브랜치 목록


- **사용법**:

```sh
x gt repo branch ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |
| `--csv` | csv 데이터 출력 |
| `--yml` | yml 데이터 출력 |


### x gt repo branch info

브랜치 상세 정보 표시


- **사용법**:

```sh
x gt repo branch info [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 브랜치 이름 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo branch create

저장소 브랜치 생성


- **사용법**:

```sh
x gt repo branch create [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 브랜치 이름 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--refs` &lt;branch&gt; | 시작 브랜치 이름 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo branch default

저장소 기본 브랜치 설정


- **사용법**:

```sh
x gt repo branch default [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 브랜치 이름 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo branch protection

저장소 보호 브랜치 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gt repo branch protection set](#x-gt-repo-branch-protection-set) | 저장소 보호 브랜치 전략 설정 |
| [x gt repo branch protection edit](#x-gt-repo-branch-protection-edit) | 저장소 보호 브랜치 전략 수정 |
| [x gt repo branch protection unset](#x-gt-repo-branch-protection-unset) | 저장소 보호 브랜치 전략 제거 |


### x gt repo branch protection set

저장소 보호 브랜치 전략 설정


- **사용법**:

```sh
x gt repo branch protection set [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 브랜치 이름 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo branch protection edit

저장소 보호 브랜치 전략 수정


- **사용법**:

```sh
x gt repo branch protection edit|ed [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 대상 브랜치 이름 또는 와일드카드 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--pusher` &lt;admin&#124;none&#124;username(separator ;)&gt; | 푸시 허용 이름 목록 |
| `--merger` &lt;admin&#124;none&#124;username(separator ;)&gt; | 병합 허용 이름 목록 |
| `--new_wildcard` &lt;wildcard&gt; | 새 와일드카드 업데이트 |


### x gt repo branch protection unset

저장소 보호 브랜치 전략 제거


- **사용법**:

```sh
x gt repo branch protection unset [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 대상 브랜치 이름 또는 와일드카드 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
