---
url: /ko/mod/gt/repo.md
---
# x gt repo

저장소 관리

## 예시

현재 사용자의 저장소를 목록으로 출력

```sh
x gt repo ll
```

현재 사용자의 저장소를 대화형 UI로 표시

```sh
x gt repo ls
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gt repo ls](#x-gt-repo-ls) | 소유자별 저장소를 대화형 UI로 표시 |
| [x gt repo browse](#x-gt-repo-browse) | 저장소를 웹 브라우저에서 열기 |
| [x gt repo ll](#x-gt-repo-ll) | 저장소 목록 |
| [x gt repo create](#x-gt-repo-create) | 저장소 생성 |
| [x gt repo edit](#x-gt-repo-edit) | 저장소 설정 수정 |
| [x gt repo rename](#x-gt-repo-rename) | 저장소 이름 변경 |
| [x gt repo info](#x-gt-repo-info) | 저장소 상세 정보 표시 |
| [x gt repo rm](#x-gt-repo-rm) | 저장소 삭제 |
| [x gt repo clear](#x-gt-repo-clear) | 저장소 비우기 |
| [x gt repo cl](#x-gt-repo-cl) | Gitee 에서 저장소 clone |
| [x gt repo fork](#x-gt-repo-fork) | Gitee 에서 저장소 fork |
| [x gt repo apply](#x-gt-repo-apply) | 선언적 설정으로 저장소 관리 |
| [x gt repo collaborator](/ko/mod/gt/repo-collaborator.md) | 저장소 멤버 관리 |
| [x gt repo pr](/ko/mod/gt/repo-pr.md) | 저장소 풀 리퀘스트 관리 |
| [x gt repo issue](/ko/mod/gt/repo-issue.md) | 저장소 이슈 관리 |
| [x gt repo tag](/ko/mod/gt/repo-tag.md) | 저장소 태그 관리 |
| [x gt repo push](/ko/mod/gt/repo-push.md) | 저장소 푸시 규칙 관리 |
| [x gt repo hook](/ko/mod/gt/repo-hook.md) | 저장소 웹훅 관리 |
| [x gt repo page](/ko/mod/gt/repo-page.md) | 저장소 페이지 관리 |
| [x gt repo commit](/ko/mod/gt/repo-commit.md) | 저장소 커밋 관리 |
| [x gt repo branch](/ko/mod/gt/repo-branch.md) | 저장소 브랜치 관리 |
| [x gt repo release](/ko/mod/gt/repo-release.md) | 저장소 릴리스 관리 |


### x gt repo ls

소유자별 저장소를 대화형 UI로 표시



`x gt repo ls` 는 편리하게 사용할 수 있도록 합쳐진 여러 명령의 축약형입니다
* `x gt user repo ls`
* `x gt org repo ls`
* `x gt enterprise repo ls`



더 많은 제어 옵션이 필요하면 해당 명령을 직접 사용하세요


- **예시**:

현재 사용자의 저장소를 대화형 UI로 표시

```sh
x gt repo ls
```

&lt;org_path&gt; 의 저장소를 대화형 UI로 표시

```sh
x gt repo ls <org_path>
```

- **사용법**:

```sh
x gt repo ls [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt; (기본 ownerPath: 현재 사용자) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |


### x gt repo browse

저장소를 웹 브라우저에서 열기



::: tip 환경 변수 `BROWSER`를 지정하면 열 때 브라우저를 사용할 수 있습니다
`BROWSER = "open -a '/Applications/Google Chrome.app'"`
:::


- **사용법**:

```sh
x gt repo browse|b <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gt repo ll

소유자별 저장소 목록



`x gt repo ls` 는 편리하게 사용할 수 있도록 합쳐진 여러 명령의 축약형입니다
* `x gt user repo ls`
* `x gt org repo ls`
* `x gt enterprise repo ls`

더 많은 제어 옵션이 필요하거나 스크립트에서 사용하려면 해당 명령을 직접 사용하세요


- **예시**:

현재 사용자의 저장소를 목록으로 출력

```sh
x gt repo ls
```

&lt;org_path&gt; 의 저장소를 목록으로 출력

```sh
x gt repo ls <org_path>
```

- **사용법**:

```sh
x gt repo ll [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt; (기본 ownerPath: 현재 사용자) |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo create

저장소 생성



`x gt repo create` 는 편리하게 사용할 수 있도록 합쳐진 여러 명령의 축약형입니다
* `x gt user repo create`
* `x gt org repo create`
* `x gt enterprise repo create`

더 많은 제어 옵션이 필요하거나 스크립트에서 사용하려면 해당 명령을 직접 사용하세요


- **예시**:

현재 사용자를 위해 &lt;repo_name&gt; 이라는 이름의 저장소 생성

```sh
x gt repo create <repo_name>
```

&lt;org_path&gt; 조직을 위해 &lt;repo_name&gt; 이라는 이름의 저장소 생성

```sh
x gt repo create <org_path>/<repo_name>
```

- **사용법**:

```sh
x gt repo create [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--access` &lt;private,public&gt; | 저장소 접근 권한 |
| `-p`, `--path` &lt;path&gt; | 저장소 경로 |
| `--description` &lt;desc&gt; | 저장소 설명 |
| `--homepage` &lt;url&gt; | 저장소 홈페이지 |
| `--gitignore_template` &lt;template_name&gt; | Git Ignore 템플릿 |
| `--license_template` &lt;license_name&gt; | 라이선스 템플릿 |
| `--no_issue` | 저장소 이슈 금지 |
| `--no_wiki` | 저장소 위키 금지 |
| `--no_comment` | 저장소 댓글 금지 |
| `--auto_init` | README로 저장소 초기화 |


### x gt repo edit

저장소 설정 수정


- **예시**:

x-cmd 저장소를 개인 저장소로 변경

```sh
x gt repo edit --access private user/x-cmd
```

저장소 "x-cmd"의 이름을 "myrepo"로 변경

```sh
x gt repo edit --name myrepo user/x-cmd
```

x-cmd 저장소의 기본 브랜치를 'main'으로 변경하고 이슈 생성을 비활성화

```sh
x gt repo edit --default_branch main --no_issues user/x-cmd
```

- **사용법**:

```sh
x gt repo edit|ed [FLAGS] <#1>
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


### x gt repo rename

저장소 이름 변경


- **사용법**:

```sh
x gt repo rename [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 이름 변경 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 원본 JSON 데이터 출력 |
| `--yes`, `-y` | 이름 변경 확인 알림 무시 |


### x gt repo info

저장소 상세 정보 표시


- **사용법**:

```sh
x gt repo info [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo rm

저장소 삭제


- **사용법**:

```sh
x gt repo rm [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--yes`, `-y` | 삭제 확인 알림 무시 |


### x gt repo clear

저장소 비우기


- **사용법**:

```sh
x gt repo clear [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--yes`, `-y` | 삭제 확인 알림 무시 |


### x gt repo cl

Gitee 에서 저장소 clone


- **사용법**:

```sh
x gt repo cl|clone <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `#2` | 디렉터리 |


### x gt repo fork

Gitee 에서 저장소 fork


- **예시**:

저장소 &lt;owner/repo&gt; 를 현재 사용자의 저장소로 fork

```sh
x gt repo fork <owner/repo>
```

- **사용법**:

```sh
x gt repo fork [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 대상 저장소 &lt;ownerPath&gt;/&lt;RepoPath&gt; |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--org` &lt;org_path&gt; | 조직으로 fork |
| `-p`, `--path` &lt;path&gt; | fork 후 저장소 경로 (기본값은 원본 저장소 경로) |
| `--name` &lt;name&gt; | fork 후 저장소 이름 (기본값은 원본 저장소 이름) |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo apply

선언적 설정으로 저장소 관리


- **예시**:

repo.yml 을 사용해 선언적 설정으로 저장소 관리

```sh
x gt repo apply ./repo.yml
```

repo.yml 을 사용해 선언적 설정으로 저장소를 관리하고, 설정의 사용자 'bot' 에 별칭 'x-cmd-bot' 지정

```sh
x gt repo apply ./repo.yml bot=x-cmd-bot
```

표준 입력의 선언적 설정 데이터로 저장소 관리

```sh
cat ./repo.yml | x gt repo apply -
```

- **사용법**:

```sh
x gt repo apply <#1> <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 선언 파일 경로(yml, json), stdin '-' |
| `#n` | 별칭 이름 목록 |
