---
url: /ko/mod/gt/repo-tag.md
---
# x gt repo tag

저장소 태그 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gt repo tag ls](#x-gt-repo-tag-ls) | 저장소 태그 목록 |
| [x gt repo tag create](#x-gt-repo-tag-create) | 저장소 태그 생성 |


### x gt repo tag ls

저장소 태그 목록


- **사용법**:

```sh
x gt repo tag ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 원본 JSON 데이터 출력 |
| `--csv` | csv 데이터 출력 |
| `--yml` | yml 데이터 출력 |


### x gt repo tag create

저장소 태그 생성


- **사용법**:

```sh
x gt repo tag create [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 생성할 태그 이름 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--refs` &lt;branch_name&gt; | 시작 지점 브랜치 이름 |
| `--message` &lt;tag_msg&gt; | 태그 메시지 |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 원본 JSON 데이터 출력 |
