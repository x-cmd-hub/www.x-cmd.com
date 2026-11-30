---
url: /ko/mod/gt/user.md
---
# x gt user

사용자 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gt user info](#x-gt-user-info) | 사용자 정보 표시 |
| [x gt user email](#x-gt-user-email) | 현재 사용자의 이메일 목록 표시 |
| [x gt user issue](#x-gt-user-issue) | 사용자의 issue 목록 |
| [x gt user ssh](#x-gt-user-ssh) | 사용자 공개 키 관리 |
| [x gt user repo](#x-gt-user-repo) | 사용자 저장소 관리 |


### x gt user info

사용자 정보 표시


- **예시**:

현재 사용자 정보 표시

```sh
x gt user info
```

&lt;username&gt; 사용자 정보 표시

```sh
x gt user info <username>
```

- **사용법**:

```sh
x gt user info [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gt user email

현재 사용자의 이메일 목록 표시


- **사용법**:

```sh
x gt user email [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gt user issue

사용자의 issue 목록


- **사용법**:

```sh
x gt user issue [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--filter` &lt;assigned,created,all&gt; | issue 필터 |
| `--state` &lt;state&gt; | issue 상태 |
| `--direction` &lt;desc,asc&gt; | 정렬 방향 |
| `--labels` &lt;labels(separator ,)&gt; | 라벨로 필터링 |
| `--since` &lt;ISO 8601&gt; | 업데이트 시작 시간 |
| `--schedule` &lt;ISO 8601&gt; | 예정 시작일 |
| `--deadline` &lt;ISO 8601&gt; | 예정 마감일 |
| `--created_at` &lt;ISO 8601&gt; | issue 생성 시간 |
| `--finished_at` &lt;ISO 8601&gt; | issue 완료 시간 |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gt user ssh

사용자 공개 키 관리


- **예시**:

현재 사용자의 SSH 공개 키 목록

```sh
x gt user ssh ls
```

stdin 으로 공개 키를 전달하여 SSH 공개 키 생성

```sh
cat ~/.ssh/id_rsa.pub | x gt user ssh create -
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gt user ssh ls](#x-gt-user-ssh-ls) | 사용자의 SSH 공개 키 목록 |
| [x gt user ssh create](#x-gt-user-ssh-create) | 사용자를 위한 SSH 공개 키 생성 |
| [x gt user ssh info](#x-gt-user-ssh-info) | SSH 공개 키 정보 출력 |
| [x gt user ssh rm](#x-gt-user-ssh-rm) | 사용자의 SSH 공개 키 삭제 |


### x gt user ssh ls

사용자의 SSH 공개 키 목록


- **사용법**:

```sh
x gt user ssh ls [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 이름 지정. 기본값은 현재 사용자 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |
| `--csv` | csv 데이터 출력 |
| `--yml` | yml 데이터 출력 |


### x gt user ssh create

사용자를 위한 SSH 공개 키 생성


- **예시**:

SSH 공개 키를 생성하며 키 제목은 &lt;title&gt; 입니다

```sh
x gt user ssh create --title <title> "ssh-rsa ..."
```

stdin 으로 SSH 공개 키를 전달하여 생성

```sh
cat ~/.ssh/id_rsa.pub | x gt user ssh create -
```

- **사용법**:

```sh
x gt user ssh create [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | SSH 공개 키, stdin '-' |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--title` &lt;title&gt; | 새 키의 설명 이름. 기본값은 키 접두사 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gt user ssh info

SSH 공개 키 정보 출력


- **사용법**:

```sh
x gt user ssh info [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 공개 키 ID (`x gt user ssh ls` 로 조회) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gt user ssh rm

사용자의 SSH 공개 키 삭제


- **사용법**:

```sh
x gt user ssh rm [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 공개 키 ID (`x gt user ssh ls` 로 조회) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--yes`, `-y` | 삭제 확인 프롬프트 무시 |


### x gt user repo

사용자 저장소 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gt user repo ll](#x-gt-user-repo-ll) | 사용자의 저장소 목록 표시 |
| [x gt user repo ls](#x-gt-user-repo-ls) | 대화형 UI로 사용자 저장소 표시 |
| [x gt user repo create](#x-gt-user-repo-create) | 현재 사용자의 저장소 생성 |


### x gt user repo ll

사용자의 저장소 목록 표시


- **예시**:

현재 사용자의 저장소 목록 표시

```sh
x gt user repo ls
```

&lt;username&gt; 사용자의 저장소 목록 표시

```sh
x gt user repo ls <username>
```

- **사용법**:

```sh
x gt user repo ll [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--type` &lt;all,public,private&gt; | 저장소 유형으로 필터링 |
| `--affiliation` &lt;owner,organization_member...&gt; | 저장소 소속 관계로 필터링 |
| `--direction` &lt;direction_way&gt; | 정렬 방향 |
| `--sort` &lt;sort_way&gt; | 정렬 방식 |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |
| `--csv` | csv 데이터 출력 |
| `--yml` | yml 데이터 출력 |


### x gt user repo ls

대화형 UI로 사용자 저장소 표시


- **예시**:

대화형 UI로 현재 사용자의 저장소 표시

```sh
x gt user repo ls
```

대화형 UI로 &lt;username&gt; 사용자의 저장소 표시

```sh
x gt user repo ls <username>
```

- **사용법**:

```sh
x gt user repo ls [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--type` &lt;all,public,private&gt; | 저장소 유형으로 필터링 |
| `--affiliation` &lt;owner,organization_member...&gt; | 저장소 소속 관계로 필터링 |
| `--direction` &lt;direction_way&gt; | 정렬 방향 |
| `--sort` &lt;sort_way&gt; | 정렬 방식 |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |


### x gt user repo create

현재 사용자의 저장소 생성


- **사용법**:

```sh
x gt user repo create [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 이름 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--access` &lt;private,public&gt; | 저장소 접근 권한 |
| `-p`, `--path` &lt;path&gt; | 저장소 경로 |
| `--description` &lt;desc&gt; | 저장소 설명 |
| `--homepage` &lt;url&gt; | 저장소 홈페이지 |
| `--gitignore_template` &lt;template_name&gt; | Git Ignore 템플릿 |
| `--license_template` &lt;license_name&gt; | 라이선스 템플릿 |
| `--no_issue` | 저장소 issue 비활성화 |
| `--no_wiki` | 저장소 wiki 비활성화 |
| `--no_comment` | 저장소 댓글 비활성화 |
| `--auto_init` | README로 저장소 초기화 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |
