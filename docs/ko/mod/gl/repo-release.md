---
url: /ko/mod/gl/repo-release.md
---
# x gl repo release

저장소 릴리스 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gl repo release ls](#x-gl-repo-release-ls) | 저장소 릴리스 목록 표시 |
| [x gl repo release create](#x-gl-repo-release-create) | 저장소 릴리스 생성 |
| [x gl repo release info](#x-gl-repo-release-info) | 저장소의 상세 정보 표시 |
| [x gl repo release edit](#x-gl-repo-release-edit) | 릴리스 정보 편집 |
| [x gl repo release rm](#x-gl-repo-release-rm) | 저장소 릴리스 제거 |
| [x gl repo release attachment](#x-gl-repo-release-attachment) | 릴리스 첨부 파일 관리 |


### x gl repo release ls

저장소 릴리스 목록 표시


- **사용법**:

```sh
x gl repo release ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo release create

저장소 릴리스 생성


- **예시**:

&lt;owner/repo&gt; 릴리스 v1.0.0을 생성할 기준 태그

```sh
x gl repo release create --repo <owner/repo> v1.0.0
```

- **사용법**:

```sh
x gl repo release create [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 릴리스를 생성할 기준 태그 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--ref` | 커밋 SHA, 다른 태그 이름 또는 브랜치 이름일 수 있습니다 |
| `--name` &lt;relese_name&gt; | 릴리스 이름 (기본값 tag_name) |
| `--description` &lt;relese_desc(support markdown)&gt; | 릴리스 설명 |
| `--milestones` &lt;str&gt; | 릴리스와 연결된 각 마일스톤의 제목 |
| `--assets_links` &lt;JSON str (stdin -)&gt; | 미리 설정된 에셋 링크의 json 객체 |
| `--released_at` &lt;ISO 8601&gt; | 릴리스가 준비된 날짜(기본값은 현재 시간) |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo release info

저장소의 상세 정보 표시


- **사용법**:

```sh
x gl repo release info [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 릴리스와 연결된 Git 태그 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--include_html_description` | true인 경우 응답에 릴리스 설명의 Markdown을 HTML로 렌더링한 내용이 포함됩니다 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo release edit

릴리스 정보 편집


- **사용법**:

```sh
x gl repo release edit|ed [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 릴리스와 연결된 Git 태그 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--name` | 릴리스 이름 |
| `--description` | 릴리스 설명. Markdown을 사용할 수 있습니다 |
| `--milestones` | 릴리스와 연결할 각 마일스톤의 제목 |
| `--released_at` | 릴리스가 준비된 날짜 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo release rm

저장소 릴리스 제거


- **사용법**:

```sh
x gl repo release rm [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 릴리스와 연결된 Git 태그 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--yes`, `-y` | 삭제 확인 프롬프트 무시 |


### x gl repo release attachment

릴리스 첨부 파일 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gl repo release attachment ls](#x-gl-repo-release-attachment-ls) | 저장소 릴리스 첨부 파일 링크 목록 표시 |
| [x gl repo release attachment info](#x-gl-repo-release-attachment-info) | 릴리스 첨부 파일의 상세 정보 표시 |
| [x gl repo release attachment create](#x-gl-repo-release-attachment-create) | 저장소 릴리스 링크 생성 |
| [x gl repo release attachment edit](#x-gl-repo-release-attachment-edit) | 저장소 릴리스 첨부 파일 링크 정보 편집 |
| [x gl repo release attachment rm](#x-gl-repo-release-attachment-rm) | 저장소 릴리스 첨부 파일 링크 제거 |
| [x gl repo release attachment upload](#x-gl-repo-release-attachment-upload) | 파일을 애셋으로 업로드하고 릴리스 애셋 링크 생성 |


### x gl repo release attachment ls

저장소 릴리스 첨부 파일 링크 목록 표시


- **사용법**:

```sh
x gl repo release attachment|asset ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--tag_name` | 릴리스와 연결된 Git 태그 |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo release attachment info

릴리스 첨부 파일의 상세 정보 표시


- **사용법**:

```sh
x gl repo release attachment|asset info [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 링크의 ID |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--tag_name` | 릴리스와 연결된 Git 태그 |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo release attachment create

저장소 릴리스 링크 생성


- **사용법**:

```sh
x gl repo release attachment|asset create [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--tag_name` | 릴리스와 연결된 Git 태그 |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--name` | 링크 이름. 링크 이름은 릴리스 내에서 고유해야 합니다 |
| `--url` | 링크의 URL |
| `--filepath` | 직접 에셋 링크를 위한 선택적 경로 |
| `--link_type` | 링크 유형 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo release attachment edit

저장소 릴리스 첨부 파일 링크 정보 편집


- **사용법**:

```sh
x gl repo release attachment|asset edit|ed [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 링크의 ID |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--tag_name` | 릴리스와 연결된 Git 태그 |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--name` | 링크 이름. 링크 이름은 릴리스 내에서 고유해야 합니다 |
| `--url` | 링크의 URL |
| `--filepath` | 직접 에셋 링크를 위한 선택적 경로 |
| `--link_type` | 링크 유형 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo release attachment rm

저장소 릴리스 첨부 파일 링크 제거


- **사용법**:

```sh
x gl repo release attachment|asset rm [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 링크의 ID |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--tag_name` | 릴리스와 연결된 Git 태그 |
| `--yes`, `-y` | 삭제 확인 프롬프트 무시 |


### x gl repo release attachment upload

파일을 애셋으로 업로드하고 릴리스 애셋 링크 생성


- **예시**:

&lt;file_path&gt; 파일을 &lt;owner/repo&gt; 저장소의 &lt;tag&gt; 릴리스 태그 첨부 파일로 업로드

```sh
x gl repo release attachment upload --repo|-r <owner/repo> --tag_name <tag> <file_path>
```

- **사용법**:

```sh
x gl repo release attachment|asset upload [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 업로드할 첨부 파일 경로 (stdin -) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--tag_name` &lt;tag&gt; | 릴리스와 연결된 Git 태그 |
| `--name` &lt;link_name&gt; | 첨부 파일 링크 이름 (기본값: 파일 이름) |
| `--filepath` &lt;path&gt; | 직접 에셋 링크를 위한 선택적 경로. (기본값: /filename) |
| `--link_type` &lt;type&gt; | 링크 유형 |
