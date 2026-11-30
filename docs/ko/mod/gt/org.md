---
url: /ko/mod/gt/org.md
---
# x gt org

조직 관리

## 예시

사용자가 속한 모든 조직 나열

```sh
x gt org ls
```

&lt;org&gt; 에 &lt;user&gt; 멤버를 추가하고 관리자 권한을 부여합니다

```sh
x gt org membership add --org <org> --role admin <user>
```

대화형 UI로 조직의 모든 공개 저장소 나열

```sh
x gt org repo ls --type public x-cmd
```

&lt;org_path&gt; 조직에 &lt;repo_name&gt; 저장소 생성

```sh
x gt org repo create <org_path>/<repo_name>
```

x-cmd 조직에서 "bug" 레이블이 있는 닫힌 issue 보기

```sh
x gt org issue --labels bug --state closed --org x-cmd
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gt org ls](#x-gt-org-ls) | 모든 조직 목록 |
| [x gt org info](#x-gt-org-info) | 조직 정보 표시 |
| [x gt org create](#x-gt-org-create) | 조직 만들기 |
| [x gt org membership](#x-gt-org-membership) | 조직 멤버 관리 |
| [x gt org repo](#x-gt-org-repo) | 조직 저장소 관리 |
| [x gt org issue](#x-gt-org-issue) | 조직 issue 목록 |
| [x gt org apply](#x-gt-org-apply) | 선언적 설정으로 조직 관리 |


### x gt org ls

모든 조직 목록


- **예시**:

사용자가 속한 모든 조직 목록

```sh
x gt org ls
```

- **사용법**:

```sh
x gt org ls
```

### x gt org info

조직 정보 표시


- **예시**:

x-cmd 조직에 대한 정보 보기

```sh
x gt org info x-cmd
```

- **사용법**:

```sh
x gt org info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 조직 경로 |


### x gt org create

조직 만들기


- **예시**:

&lt;org&gt; 라는 이름의 조직 만들기

```sh
x gt org create <org>
```

- **사용법**:

```sh
x gt org create <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 조직 이름 |


### x gt org membership

조직 멤버 관리


- **예시**:

대화형 UI로 모든 조직 구성원 나열

```sh
x gt org membership ls --org x-cmd
```

&lt;org&gt; 에 &lt;user&gt; 멤버를 추가하고 관리자 권한을 부여

```sh
x gt org membership add --org <org> --role admin <user>
```

조직 &lt;org&gt; 에서 &lt;user&gt; 멤버 제거

```sh
x gt org membership rm --org <org> <user>
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gt org membership ls](#x-gt-org-membership-ls) | 대화형 UI로 조직 멤버십 표시 |
| [x gt org membership ll](#x-gt-org-membership-ll) | 조직 구성원 목록 |
| [x gt org membership info](#x-gt-org-membership-info) | 팀 멤버십 정보 표시 |
| [x gt org membership add](#x-gt-org-membership-add) | 조직에 구성원 추가 |
| [x gt org membership edit](#x-gt-org-membership-edit) | 조직 멤버 역할 갱신 |
| [x gt org membership rm](#x-gt-org-membership-rm) | 조직에서 구성원 삭제 |


### x gt org membership ls

대화형 UI로 조직 멤버십 표시


- **예시**:

대화형 UI를 사용해 x-cmd 조직의 모든 구성원 나열

```sh
x gt org membership ls --org x-cmd
```

- **사용법**:

```sh
x gt org membership|member ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--org` &lt;org_path&gt; | 조직 스페이스 주소 |
| `--role` &lt;all,member,admin"&gt; | 멤버 역할 필터 |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |
| `--csv` | CSV 데이터 출력 |
| `--yml` | YML 데이터 출력 |


### x gt org membership ll

조직 구성원 목록


- **예시**:

터미널 테이블로 x-cmd 조직의 모든 구성원 나열

```sh
x gt org membership ll --org x-cmd
```

- **사용법**:

```sh
x gt org membership|member ll [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--org` &lt;org_path&gt; | 조직 스페이스 주소 |
| `--role` &lt;all,member,admin"&gt; | 멤버 역할 필터 |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |
| `--csv` | CSV 데이터 출력 |
| `--yml` | YML 데이터 출력 |


### x gt org membership info

팀 멤버십 정보 표시


- **예시**:

조직 &lt;org&gt; 에서 &lt;user&gt; 멤버 정보 보기

```sh
x gt org membership info --org <org> <user>
```

- **사용법**:

```sh
x gt org membership|member info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 경로 |


### x gt org membership add

조직에 구성원 추가


- **예시**:

&lt;org&gt; 에 &lt;user&gt; 멤버 추가

```sh
x gt org membership add --org <org> <user>
```

&lt;org&gt; 에 &lt;user&gt; 멤버를 추가하고 관리자 권한을 부여

```sh
x gt org membership add --org <org> --role admin <user>
```

- **사용법**:

```sh
x gt org membership|member add <#n> <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` |  |
| `#1` | 사용자 로그인 경로 |


### x gt org membership edit

조직 멤버 역할 갱신


- **예시**:

조직 &lt;org&gt; 에서 &lt;user&gt; 멤버를 관리자 권한으로 변경

```sh
x gt org membership edit --org <org> --role admin <user>
```

- **사용법**:

```sh
x gt org membership|member edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 경로 |


### x gt org membership rm

조직에서 구성원 삭제


- **예시**:

조직 &lt;org&gt; 에서 &lt;user&gt; 멤버 제거

```sh
x gt org membership rm --org <org> <user>
```

- **사용법**:

```sh
x gt org membership|member rm <#1> <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 경로 |
| `#n` |  |


### x gt org repo

조직 저장소 관리


- **예시**:

조직 &lt;org_path&gt; 에 &lt;repo_name&gt; 저장소 만들기

```sh
x gt org repo create <org_path>/<repo_name>
```

x-cmd 저장소를 비공개 저장소로 변경

```sh
x gt org repo edit --access private x-cmd/x-cmd
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gt org repo ls](#x-gt-org-repo-ls) | 대화형 UI로 조직 저장소 표시 |
| [x gt org repo ll](#x-gt-org-repo-ll) | 조직 저장소 목록 |
| [x gt org repo create](#x-gt-org-repo-create) | 조직 저장소 만들기 |
| [x gt org repo edit](#x-gt-org-repo-edit) | 조직 저장소 설정 편집 |


### x gt org repo ls

대화형 UI로 조직 저장소 표시


- **예시**:

대화형 UI로 조직의 모든 공개 저장소 나열

```sh
x gt org repo ls --type public x-cmd
```

- **사용법**:

```sh
x gt org repo ls [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 조직 경로 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--type` &lt;all,private,public&gt; | 유형으로 필터링 |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gt org repo ll

조직 저장소 목록


- **예시**:

표로 조직의 모든 공개 저장소 나열

```sh
x gt org repo ll --type public x-cmd
```

- **사용법**:

```sh
x gt org repo ll [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 조직 경로 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--type` &lt;all,private,public&gt; | 유형으로 필터링 |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gt org repo create

조직 저장소 만들기


- **예시**:

조직 &lt;org_path&gt; 에 &lt;repo_name&gt; 저장소 만들기

```sh
x gt org repo create <org_path>/<repo_name>
```

조직 &lt;org_path&gt; 에 &lt;repo_name&gt; 저장소 만들기

```sh
x gt org repo create --org <org_path> <repo_name>
```

- **사용법**:

```sh
x gt org repo create [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 이름 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--org` &lt;org_path&gt; | 조직 공간 경로 |
| `-p`, `--path` &lt;path&gt; | 저장소 경로 |
| `--description` &lt;desc&gt; | 저장소 설명 |
| `--homepage` &lt;url&gt; | 저장소 홈페이지 |
| `--gitignore_template` &lt;template_name&gt; | Git Ignore 템플릿 |
| `--license_template` &lt;license_name&gt; | 라이선스 템플릿 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |
| `--no_issue` | 저장소 이슈 금지 |
| `--no_wiki` | 저장소 위키 금지 |
| `--no_comment` | 저장소 댓글 금지 |
| `--auto_init` | README로 저장소 초기화 |


### x gt org repo edit

조직 저장소 설정 편집


- **예시**:

x-cmd 저장소를 비공개 저장소로 변경

```sh
x gt org repo edit --access private x-cmd/x-cmd
```

저장소 "x-cmd" 의 이름을 "myrepo" (으)로 변경

```sh
x gt org repo edit --name myrepo x-cmd/x-cmd
```

- **사용법**:

```sh
x gt org repo edit|ed [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--name` &lt;rename&gt; | 저장소 이름 변경 |
| `--access` &lt;private,public&gt; | 저장소 접근 권한 |
| `-p`, `--path` &lt;path&gt; | 저장소 경로 |
| `--description` &lt;desc&gt; | 저장소 설명 |
| `--homepage` &lt;url&gt; | 저장소 홈페이지 |
| `--default_branch` &lt;branch_name&gt; | 저장소 기본 브랜치 |
| `--default_merge_method` &lt;way&gt; | 저장소 기본 PR 병합 방식 |
| `--no_issue` | 저장소 issue 금지 |
| `--no_wiki` | 저장소 위키 금지 |
| `--no_comment` | 저장소 댓글 금지 |
| `--no_security_hole` | 저장소 issue 공개 접근 금지 |
| `--no_pull_requests` | 저장소 풀 리퀘스트 금지 |
| `--no_online_edit` | 저장소 온라인 편집 금지 |
| `--no_lightweight_pr` | 저장소 라이트 풀 리퀘스트 금지 |
| `--yes`, `-y` | 명령줄에서 비공개 접근 변경 확인을 건너뛴다 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gt org issue

조직 issue 목록


- **예시**:

x-cmd 조직의 issue 목록

```sh
x gt org issue --org x-cmd
```

x-cmd 조직에서 라벨 "bug" 이 붙은 닫힌 issue 보기

```sh
x gt org issue --labels bug --state closed --org x-cmd
```

- **사용법**:

```sh
x gt org issue [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--org` &lt;org_path&gt; | 조직 경로 |
| `--direction` &lt;asc,desc&gt; | 정렬 방향 |
| `--sort` &lt;created,updated&gt; | 정렬 방식 |
| `--state` &lt;open,progressing,closed,rejected&gt; | 이슈 상태 |
| `--filter` &lt;assigned,created,all&gt; | 이슈 필터 |
| `--labels` &lt;label(separator ,)&gt; | 라벨 필터 |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gt org apply

선언적 설정으로 조직 관리


- **예시**:

선언 파일 org.yml 로 조직을 관리

```sh
x gt org apply ./org.yml
```

선언 파일 org.yml 로 조직을 관리하고 설정의 사용자 'bot' 을 별칭 'x-cmd-bot' 으로 지정

```sh
x gt org apply ./org.yml bot=x-cmd-bot
```

표준 입력의 선언 설정 데이터로 조직 관리

```sh
cat ./org.yml | x gt org apply -
```

- **사용법**:

```sh
x gt org apply <#1> <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 선언 파일 경로(yml, json), stdin '-' |
| `#n` | 별칭 이름 목록 |
