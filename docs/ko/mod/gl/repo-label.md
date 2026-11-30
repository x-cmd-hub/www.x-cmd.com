---
url: /ko/mod/gl/repo-label.md
---
# x gl repo label

저장소 라벨 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gl repo label ls](#x-gl-repo-label-ls) | 저장소 라벨 목록 표시 |
| [x gl repo label create](#x-gl-repo-label-create) | 저장소 라벨 생성 |
| [x gl repo label get](#x-gl-repo-label-get) | 단일 라벨 가져오기 |
| [x gl repo label rm](#x-gl-repo-label-rm) | 라벨 삭제 |


### x gl repo label ls

저장소 라벨 목록 표시


- **사용법**:

```sh
x gl repo label ls [OPTIONS] [FLAGS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--with_counts` |  | 이슈 및 머지 요청 수를 포함할지 여부 |
| `--include_ancestor_groups` |  | 검색 조건과 일치하는 라벨 목록 반환 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--search` | 라벨 필터링에 사용할 키워드 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo label create

저장소 라벨 생성


- **사용법**:

```sh
x gl repo label create [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 라벨 이름 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--color` | 라벨의 색상이며 선행 # 기호와 함께 6자리 16진수 표기 |
| `--description` | 라벨 설명 |
| `--priority` | 라벨의 우선순위. 0 이상이어야 하며, 우선순위를 제거하려면 null이어야 합니다 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo label get

단일 라벨 가져오기


- **사용법**:

```sh
x gl repo label get [OPTIONS] [FLAGS]
```

- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--include_ancestor_groups` |  | 검색 조건과 일치하는 라벨 목록 반환 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--label_id` | 프로젝트 라벨의 ID 또는 제목 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo label rm

라벨 삭제


- **사용법**:

```sh
x gl repo label rm [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--label_id` | 프로젝트 라벨의 ID 또는 제목 |
| `--yes`, `-y` | 삭제 확인 프롬프트 무시 |
