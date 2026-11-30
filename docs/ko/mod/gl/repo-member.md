---
url: /ko/mod/gl/repo-member.md
---
# x gl repo member

저장소 멤버 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gl repo member ls](#x-gl-repo-member-ls) | 저장소 멤버 목록 표시 |
| [x gl repo member info](#x-gl-repo-member-info) | 저장소 멤버 사용자 정보 표시 |
| [x gl repo member add](#x-gl-repo-member-add) | 저장소 멤버 추가 |
| [x gl repo member edit](#x-gl-repo-member-edit) | 저장소 멤버 업데이트 |
| [x gl repo member rm](#x-gl-repo-member-rm) | 저장소 멤버 제거 |


### x gl repo member ls

저장소 멤버 목록 표시


- **사용법**:

```sh
x gl repo member|collaborator ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--query` | 특정 사용자 검색 |
| `--skip_users` | 지정된 ID를 가진 사용자 필터링 |
| `--show_seat_info` | 사용자 좌석 정보 표시 |
| `--page` | 대상 페이지 |
| `--per_page` | 페이지당 데이터 수 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo member info

저장소 멤버 사용자 정보 표시


- **사용법**:

```sh
x gl repo member|collaborator info [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;user_path&gt; 또는 .id=&lt;user_id&gt; |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo member add

저장소 멤버 추가


- **예시**:

사용자 &lt;user_path&gt;를 개발자(30 접근 수준)로 &lt;owner/repo&gt; 저장소에 추가

```sh
x gl repo member add --repo <owner/repo> --access_level developer <user_path>
```

- **사용법**:

```sh
x gl repo member|collaborator add [OPTIONS] [FLAGS] <#1> <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;user_path&gt; 또는 .id=&lt;user_id&gt; |
| `#n` |  |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--access_level` &lt;Number,guest,reporter,developer,maintainer,owner&gt; |  | 유효한 접근 수준 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--expires_at` | YEAR-MONTH-DAY 형식의 날짜 문자열 |
| `--invite_source` | 멤버 생성 프로세스를 시작하는 초대의 출처 |
| `--tasks_to_be_done` | 초대된 사용자가 집중해야 할 작업 |
| `--tasks_repo_id` | 작업 이슈를 만들 프로젝트 ID |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo member edit

저장소 멤버 업데이트


- **사용법**:

```sh
x gl repo member|collaborator edit|ed [OPTIONS] [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;user_path&gt; 또는 .id=&lt;user_id&gt; |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--access_level` &lt;Number,guest,reporter,developer,maintainer,owner&gt; |  | 유효한 접근 수준 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--expires_at` | YEAR-MONTH-DAY 형식의 날짜 문자열 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo member rm

저장소 멤버 제거


- **사용법**:

```sh
x gl repo member|collaborator rm [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;user_path&gt; 또는 .id=&lt;user_id&gt; |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |
| `--unassign_issuables` | 할당 가능한 항목의 할당 해제 |
| `--yes`, `-y` | 삭제 확인 프롬프트 무시 |
