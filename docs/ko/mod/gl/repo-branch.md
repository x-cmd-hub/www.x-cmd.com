---
url: /ko/mod/gl/repo-branch.md
---
# x gl repo branch

저장소 브랜치 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gl repo branch ls](#x-gl-repo-branch-ls) | 저장소 브랜치 목록 표시 |
| [x gl repo branch info](#x-gl-repo-branch-info) | 저장소 브랜치 정보 가져오기 |
| [x gl repo branch rm](#x-gl-repo-branch-rm) | 저장소 브랜치 삭제 |
| [x gl repo branch default](#x-gl-repo-branch-default) | 기본 브랜치 설정 |
| [x gl repo branch protection](#x-gl-repo-branch-protection) | 보호된 브랜치 관리 |


### x gl repo branch ls

저장소 브랜치 목록 표시


- **사용법**:

```sh
x gl repo branch ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--search` &lt;owner/repo&gt; | 검색 문자열을 포함하는 브랜치 목록 반환 |
| `--page` | 대상 페이지 |
| `--per_page` | 페이지당 데이터 수 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo branch info

저장소 브랜치 정보 가져오기


- **사용법**:

```sh
x gl repo branch info [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 브랜치 이름 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo branch rm

저장소 브랜치 삭제


- **사용법**:

```sh
x gl repo branch rm [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 브랜치 이름 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--merged` | 저장소 기본 브랜치에 병합된 모든 브랜치 삭제 |


### x gl repo branch default

기본 브랜치 설정


- **사용법**:

```sh
x gl repo branch default [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 브랜치 이름 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo branch protection

보호된 브랜치 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gl repo branch protection info](#x-gl-repo-branch-protection-info) | 보호된 브랜치 정보 |
| [x gl repo branch protection ls](#x-gl-repo-branch-protection-ls) | 보호된 브랜치 목록 |
| [x gl repo branch protection unset](#x-gl-repo-branch-protection-unset) | 브랜치 보호 제거 |
| [x gl repo branch protection set](#x-gl-repo-branch-protection-set) | 브랜치를 보호된 브랜치로 설정 |


### x gl repo branch protection info

보호된 브랜치 정보


- **사용법**:

```sh
x gl repo branch protection info [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 브랜치 이름 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo branch protection ls

보호된 브랜치 목록


- **사용법**:

```sh
x gl repo branch protection ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--search` | 검색할 보호된 브랜치의 이름 또는 이름 일부 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo branch protection unset

브랜치 보호 제거


- **사용법**:

```sh
x gl repo branch protection unset [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 브랜치 이름 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |


### x gl repo branch protection set

브랜치를 보호된 브랜치로 설정


- **사용법**:

```sh
x gl repo branch protection set [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 브랜치 이름 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--push_access_level` | push에 허용되는 접근 수준 (기본값: 40) |
| `--merge_access_level` | 병합에 허용되는 접근 수준 (기본값: 40) |
| `--unprotect_access_level` | 보호 해제에 허용되는 접근 수준 (기본값: 40) |
| `--allow_force_push` | push 권한이 있는 모든 사용자가 강제 push를 할 수 있도록 허용 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |
