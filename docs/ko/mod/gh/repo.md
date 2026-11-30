---
url: /ko/mod/gh/repo.md
---
# x gh repo

저장소 관리

## 예시

현재 사용자의 저장소를 목록으로 출력

```sh
x gh repo ls
```

대화형 UI로 현재 사용자의 저장소를 표시

```sh
x gh repo app
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gh repo ls](#x-gh-repo-ls) | 대화형 UI로 소유자별 저장소 표시 |
| [x gh repo ll](#x-gh-repo-ll) | 소유자별 저장소 나열 |
| [x gh repo info](#x-gh-repo-info) | 저장소 상세 정보 표시 |
| [x gh repo create](#x-gh-repo-create) | 저장소 생성 |
| [x gh repo edit](#x-gh-repo-edit) | 저장소 설정 수정 |
| [x gh repo rename](#x-gh-repo-rename) | 저장소 이름 변경 |
| [x gh repo rm](#x-gh-repo-rm) | 저장소 삭제 |
| [x gh repo browse](#x-gh-repo-browse) | 웹 브라우저에서 저장소 열기 |
| [x gh repo cl](#x-gh-repo-cl) | GitHub 에서 저장소를 복제 |
| [x gh repo fork](#x-gh-repo-fork) | GitHub 에서 저장소를 포크 |
| [x gh repo download](#x-gh-repo-download) | GitHub 에서 저장소 아카이브 다운로드 |
| [x gh repo apply](#x-gh-repo-apply) | 선언형 설정으로 저장소 관리 |
| [x gh repo team](#x-gh-repo-team) | 저장소 팀 나열 |
| [x gh repo collaborator](/ko/mod/gh/repo-collaborator.md) | 저장소 협업자 관리 |
| [x gh repo file](/ko/mod/gh/repo-file.md) | 저장소 협업자 관리 |
| [x gh repo pr](/ko/mod/gh/repo-pr.md) | 저장소 풀 리퀘스트 관리 |
| [x gh repo hook](/ko/mod/gh/repo-hook.md) | 저장소 웹훅 관리 |
| [x gh repo branch](/ko/mod/gh/repo-branch.md) | 저장소 브랜치 관리 |
| [x gh repo tag](/ko/mod/gh/repo-tag.md) | 저장소 태그 관리 |
| [x gh repo release](/ko/mod/gh/repo-release.md) | 저장소 릴리스 관리 |
| [x gh repo label](/ko/mod/gh/repo-label.md) | 저장소 이슈 라벨 관리 |
| [x gh repo topic](/ko/mod/gh/repo-topic.md) | 저장소 토픽 관리 |


### x gh repo ls

대화형 UI로 소유자별 저장소를 표시



`x gh repo ls` 는 여러 명령을 편리하게 함께 쓰기 위한 복합 명령입니다
* `x gh user repo ls`
* `x gh org repo ls`



더 세밀한 제어가 필요하면 이들을 사용하세요


- **예시**:

대화형 UI로 현재 사용자의 저장소를 표시

```sh
x gh repo ls
```

대화형 UI로 &lt;org_path&gt; 의 저장소를 표시

```sh
x gh repo ls <org_path>
```

대화형 UI로 현재 모든 공개 저장소를 나열

```sh
x gh repo ls --type public
```

대화형 UI로 현재 공개 저장소를 생성일 순으로 나열

```sh
x gh repo ls --type public --sort created
```

- **사용법**:

```sh
x gh repo ls <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 소유자 경로 |


### x gh repo ll

소유자별 저장소 나열



`x gh repo ll` 는 여러 명령을 편리하게 함께 쓰기 위한 복합 명령입니다
* `x gh user repo ll`
* `x gh org repo ll`

더 세밀한 제어가 필요하거나 스크립트에서 사용하려면 이들을 사용하세요


- **예시**:

현재 사용자의 저장소를 목록으로 출력

```sh
x gh repo ll
```

&lt;org_path&gt; 의 저장소를 목록으로 출력

```sh
x gh repo ll <org_path>
```

터미널 테이블로 현재 모든 공개 저장소를 나열

```sh
x gh repo ll --type public
```

터미널 테이블로 현재 공개 저장소를 생성일 순으로 나열

```sh
x gh repo ll --type public --sort created
```

- **사용법**:

```sh
x gh repo ll <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 소유자 경로 |


### x gh repo info

저장소 상세 정보 표시


- **예시**:

x-cmd 저장소 정보 보기

```sh
x gh repo info x-cmd/x-cmd
```

- **사용법**:

```sh
x gh repo info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo create

저장소 생성



`x gh repo create` 는 여러 명령을 편리하게 함께 쓰기 위한 복합 명령입니다
* `x gh user repo create`
* `x gh org repo create`

더 세밀한 제어가 필요하거나 스크립트에서 사용하려면 이들을 사용하세요


- **예시**:

x-cmd 라는 이름의 공개 저장소를 생성

```sh
x gh repo create --access public x-cmd
```

BSD-2-Clause 라이선스와 설명 "it is my repo" 를 갖춘 "x-cmd" 라는 이름의 GitHub 저장소를 생성

```sh
x gh repo create --license_template BSD-2-Clause --description "it is my repo" x-cmd
```

- **사용법**:

```sh
x gh repo create <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo edit

저장소 설정 수정


- **예시**:

x-cmd 저장소를 비공개 저장소로 변경

```sh
x gh repo edit --access private user/x-cmd
```

저장소 "x-cmd" 의 이름을 "myrepo" 로 변경

```sh
x gh repo edit --name myrepo user/x-cmd
```

x-cmd 저장소의 기본 브랜치를 'main' 으로 변경하고 이슈 생성을 비활성화

```sh
x gh repo edit --default_branch main --no_issues user/x-cmd
```

- **사용법**:

```sh
x gh repo edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | '&lt;소유자 경로&gt;/&lt;저장소 경로&gt;' |


### x gh repo rename

저장소 이름 변경


- **예시**:

저장소 이름 변경 &lt;owner&gt;/&lt;old_name&gt; =&gt; &lt;new_name&gt;

```sh
x gh repo rename -r <owner>/<old_name> <new_name>
```

- **사용법**:

```sh
x gh repo rename <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 이름 변경 |


### x gh repo rm

저장소 삭제


- **예시**:

&lt;owner&gt;/&lt;repo&gt; 저장소를 삭제

```sh
x gh repo rm <owner>/<repo>
```

- **사용법**:

```sh
x gh repo rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo browse

웹 브라우저에서 저장소 열기


- **사용법**:

```sh
x gh repo browse|b <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo cl

GitHub 에서 저장소를 복제


- **사용법**:

```sh
x gh repo cl|clone <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `#2` | 디렉터리 |


### x gh repo fork

GitHub 에서 저장소를 포크


- **예시**:

&lt;owner/repo&gt; 저장소를 현재 사용자의 저장소로 포크

```sh
x gh repo fork <owner/repo>
```

- **사용법**:

```sh
x gh repo fork <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 대상 저장소 &lt;ownerPath&gt;/&lt;RepoPath&gt; |


### x gh repo download

GitHub 에서 저장소 아카이브 다운로드


- **예시**:

&lt;owner&gt;/&lt;repo&gt; 저장소 기본 브랜치의 tar 아카이브를 현재 디렉터리에 다운로드

```sh
x gh repo download <owner>/<repo>
```

&lt;owner&gt;/&lt;repo&gt; 저장소에서 지정한 ref &lt;commit SHA&#124;branch&#124;tag&gt; 의 zip 아카이브를 현재 디렉터리에 다운로드

```sh
x gh repo download <owner>/<repo>@<git_ref> ./<repo>.zip
```

&lt;owner&gt;/&lt;repo&gt; 저장소를 다운로드하고 아카이브 파일을 디렉터리 경로 &lt;dir&gt; 로 압축 해제

```sh
x gh repo download <owner>/<repo> ./<dir>
```

- **사용법**:

```sh
x gh repo download <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt;/&lt;RepoPath&gt; (기본 브랜치) 또는 &lt;ownerPath&gt;/&lt;RepoPath&gt;@&lt;ref&gt; |
| `#2` | .tar.gz 또는 .zip 아카이브 파일 경로, 또는 아카이브를 디렉터리 경로로 압축 해제 |


### x gh repo apply

선언형 설정으로 저장소 관리


- **예시**:

repo.yml 선언형 설정으로 저장소 관리

```sh
x gh repo apply ./repo.yml
```

repo.yml 선언형 설정으로 저장소를 관리하고 설정에 있는 사용자 'bot' 별칭 이름을 'x-cmd-bot' 로 교체

```sh
x gh repo apply ./repo.yml bot=x-cmd-bot
```

선언형 설정으로 표준 입력의 설정 데이터를 사용해 저장소 관리

```sh
cat ./repo.yml | x gh repo apply -
```

- **사용법**:

```sh
x gh repo apply <#1> <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 선언 파일 경로 (yml, json), 표준 입력 '-' |
| `#n` | 별칭 치환 목록 |


### x gh repo team

저장소 팀 나열


- **사용법**:

```sh
x gh repo team
```