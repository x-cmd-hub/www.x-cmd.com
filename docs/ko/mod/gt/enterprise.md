---
url: /ko/mod/gt/enterprise.md
---
# x gt enterprise

기업 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gt enterprise ls](#x-gt-enterprise-ls) | 모든 기업 목록 |
| [x gt enterprise info](#x-gt-enterprise-info) | 기업 상세 정보 표시 |
| [x gt enterprise repo](#x-gt-enterprise-repo) | 기업 저장소 관리 |
| [x gt enterprise member](#x-gt-enterprise-member) | 기업 멤버 관리 |
| [x gt enterprise issue](#x-gt-enterprise-issue) | 기업 issue 관리 |


### x gt enterprise ls

모든 기업 목록


- **사용법**:

```sh
x gt enterprise|ent ls
```

### x gt enterprise info

기업 상세 정보 표시


- **사용법**:

```sh
x gt enterprise|ent info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 엔터프라이즈 공간 주소 |


### x gt enterprise repo

기업 저장소 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gt enterprise repo ls](#x-gt-enterprise-repo-ls) | 기업 저장소 목록 |
| [x gt enterprise repo ll](#x-gt-enterprise-repo-ll) | 대화형 UI로 기업 저장소 보기 |
| [x gt enterprise repo create](#x-gt-enterprise-repo-create) | 기업 저장소 만들기 |


### x gt enterprise repo ls

기업 저장소 목록


- **사용법**:

```sh
x gt enterprise|ent repo ls [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 엔터프라이즈 공간 주소 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--type` &lt;all,public,internal,private&gt; | 저장소 유형으로 필터링 |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--direct` | 직접 연결된 저장소만 가져오기 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |
| `--csv` | CSV 데이터 출력 |
| `--yml` | YML 데이터 출력 |


### x gt enterprise repo ll

대화형 UI로 기업 저장소 보기


- **사용법**:

```sh
x gt enterprise|ent repo ll [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 엔터프라이즈 공간 주소 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo_type` &lt;all&#124;public&#124;internal&#124;private&gt; | 유형 |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--direct` | 직접 연결된 저장소만 가져오기 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |
| `--csv` | CSV 데이터 출력 |
| `--yml` | YML 데이터 출력 |


### x gt enterprise repo create

기업 저장소 만들기


- **예시**:

&lt;enterprise&gt; 기업에 &lt;repo_name&gt; 저장소 만들기

```sh
x gt enterprise repo create <enterprise>/<repo_name>
```

&lt;enterprise&gt; 기업에 &lt;repo_name&gt; 저장소 만들기

```sh
x gt enterprise repo create --enterprise <enterprise> <repo_name>
```

- **사용법**:

```sh
x gt enterprise|ent repo create [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 이름 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--enterprise`, `-e` &lt;enterprise_address&gt; | 엔터프라이즈 공간 주소 |
| `-p`, `--path` &lt;repo_path&gt; | 저장소 경로 |
| `--access` &lt;private,public,innerSource&gt; | 저장소 접근 |
| `--description` &lt;desc&gt; | 설명 |
| `--homepage` &lt;url&gt; | 홈페이지 |
| `--gitignore_template` &lt;template_name&gt; | Git Ignore 템플릿 |
| `--license_template` &lt;license_name&gt; | 라이선스 템플릿 |
| `--project_creator` &lt;username&gt; | 저장소 관리자 |
| `--members` &lt;login or email(separator ,)&gt; | 멤버(사용자 로그인 또는 이메일) |
| `--no_issue` | 저장소 issue 사용 안 함 |
| `--no_wiki` | 저장소 wiki 사용 안 함 |
| `--no_comment` | 저장소 댓글 사용 안 함 |
| `--auto_init` | README 로 저장소 초기화 |
| `--outsourced` | 저장소를 외부 관리로 표시 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gt enterprise member

기업 멤버 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gt enterprise member ls](#x-gt-enterprise-member-ls) | 대화형 UI로 기업 멤버 저장소 보기 |
| [x gt enterprise member ll](#x-gt-enterprise-member-ll) | 기업 멤버 목록 |
| [x gt enterprise member add](#x-gt-enterprise-member-add) | 기업 멤버 추가 |
| [x gt enterprise member edit](#x-gt-enterprise-member-edit) | 기업 멤버 정보 편집 |
| [x gt enterprise member info](#x-gt-enterprise-member-info) | 멤버 사용자 정보 표시 |
| [x gt enterprise member rm](#x-gt-enterprise-member-rm) | 멤버 삭제 |


### x gt enterprise member ls

대화형 UI로 기업 멤버 저장소 보기


- **사용법**:

```sh
x gt enterprise|ent member ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | 엔터프라이즈 공간 주소 |
| `--role` &lt;all&#124;member&#124;admin&gt; | 역할 유형으로 필터링 |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |
| `--csv` | CSV 데이터 출력 |
| `--yml` | YML 데이터 출력 |


### x gt enterprise member ll

기업 멤버 목록


- **사용법**:

```sh
x gt enterprise|ent member ll [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | 엔터프라이즈 공간 주소 |
| `--role` &lt;all&#124;member&#124;admin&gt; | 역할 유형으로 필터링 |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |
| `--csv` | CSV 데이터 출력 |
| `--yml` | YML 데이터 출력 |


### x gt enterprise member add

기업 멤버 추가


- **사용법**:

```sh
x gt enterprise|ent member add [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 주소 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | 엔터프라이즈 공간 주소 |
| `--role` &lt;member&#124;admin&#124;outsourced&gt; | 멤버 역할 |
| `--email` &lt;email&gt; | 멤버 이메일 |
| `--name` &lt;mark_name&gt; | 멤버 실명(메모 이름) |


### x gt enterprise member edit

기업 멤버 정보 편집


- **사용법**:

```sh
x gt enterprise|ent member edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 주소 |


### x gt enterprise member info

멤버 사용자 정보 표시


- **사용법**:

```sh
x gt enterprise|ent member info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 주소 |


### x gt enterprise member rm

멤버 삭제


- **사용법**:

```sh
x gt enterprise|ent member rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 주소 |


### x gt enterprise issue

기업 issue 관리


- **예시**:

&lt;enterprise&gt; 기업에서 담당자 &lt;username&gt; 의 열린 issue 모두 보기

```sh
x gt enterprise issue ls --enterprise <enterprise> --assignee <username>
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gt enterprise issue ls](#x-gt-enterprise-issue-ls) | 기업 issue 목록 |
| [x gt enterprise issue info](#x-gt-enterprise-issue-info) | 기업 issue 정보 보기 |


### x gt enterprise issue ls

기업 issue 목록


- **사용법**:

```sh
x gt enterprise|ent issue ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | 엔터프라이즈 공간 주소 |
| `--direction` &lt;asc,desc&gt; | 정렬 방향 |
| `--sort` &lt;created,updated&gt; | 정렬 방식 |
| `--state` &lt;open,progressing,closed,rejected&gt; | issue 상태 |
| `--labels` &lt;label(separator ,)&gt; | 레이블 필터 |
| `--milestone` &lt;id&gt; | 마일스톤 ID |
| `--assignee` &lt;username&gt; | 담당자 |
| `--creator` &lt;username&gt; | 생성자 |
| `--program` &lt;project_name&gt; | 프로그램 이름 |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gt enterprise issue info

기업 issue 정보 보기


- **사용법**:

```sh
x gt enterprise|ent issue info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | issue 번호(대소문자 구분. # 없이 입력) |
