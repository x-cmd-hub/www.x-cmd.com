---
url: /ko/mod/gl/repo-tag.md
---
# x gl repo tag

저장소 태그 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gl repo tag ls](#x-gl-repo-tag-ls) | 저장소 태그 목록 표시 |
| [x gl repo tag info](#x-gl-repo-tag-info) | 저장소 태그 정보 표시 |
| [x gl repo tag create](#x-gl-repo-tag-create) | 저장소 태그 생성 |
| [x gl repo tag rm](#x-gl-repo-tag-rm) | 저장소 태그 제거 |


### x gl repo tag ls

저장소 태그 목록 표시


- **사용법**:

```sh
x gl repo tag ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--order_by` | 태그를 이름 또는 업데이트 필드 기준으로 정렬하여 반환합니다. 기본값은 updated |
| `--sort` | 태그를 오름차순 또는 내림차순으로 정렬하여 반환합니다. 기본값은 desc |
| `--include_html_description` | 검색 조건과 일치하는 태그 목록 반환 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo tag info

저장소 태그 정보 표시


- **사용법**:

```sh
x gl repo tag info [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 태그 이름 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo tag create

저장소 태그 생성


- **사용법**:

```sh
x gl repo tag create [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 태그 이름 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--ref` | 커밋 SHA, 다른 태그 이름 또는 브랜치 이름을 사용하여 태그 생성 |
| `--message` | 주석이 있는 태그를 생성합니다 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo tag rm

저장소 태그 제거


- **사용법**:

```sh
x gl repo tag rm [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 태그 이름 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--yes`, `-y` | 삭제 확인 프롬프트 무시 |
