---
url: /ko/mod/gt/repo-collaborator.md
---
# x gt repo collaborator

저장소 멤버 관리

## 예시

저장소 &lt;owner&gt;/&lt;repo&gt; 의 멤버 목록

```sh
x gt repo collaborator ls --repo <owner>/<repo>
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gt repo collaborator ls](#x-gt-repo-collaborator-ls) | 멤버의 저장소를 대화형 UI로 표시 |
| [x gt repo collaborator ll](#x-gt-repo-collaborator-ll) | 저장소 멤버 목록 |
| [x gt repo collaborator add](#x-gt-repo-collaborator-add) | 저장소 멤버 추가 |
| [x gt repo collaborator edit](#x-gt-repo-collaborator-edit) | 저장소 멤버 권한 수정 |
| [x gt repo collaborator rm](#x-gt-repo-collaborator-rm) | 저장소 멤버 제거 |


### x gt repo collaborator ls

멤버의 저장소를 대화형 UI로 표시


- **예시**:

현재 저장소의 멤버를 대화형 UI로 표시

```sh
x gt repo collaborator ls --repo <repo>
```

조직 저장소 &lt;org_path&gt;/&lt;repo&gt; 의 멤버를 대화형 UI로 표시

```sh
x gt repo collaborator ls --repo <org_path>/<repo>
```

- **사용법**:

```sh
x gt repo collaborator ls [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |
| `--csv` | csv 데이터 출력 |
| `--yml` | yml 데이터 출력 |


### x gt repo collaborator ll

저장소 멤버 목록


- **예시**:

현재 사용자의 저장소 멤버 목록

```sh
x gt repo collaborator ls --repo <repo>
```

조직 저장소 &lt;org_path&gt;/&lt;repo&gt; 의 멤버 목록

```sh
x gt repo collaborator ls --repo <org_path>/<repo>
```

- **사용법**:

```sh
x gt repo collaborator ll [FLAGS]
```

- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--page` &lt;num&gt; | 대상 페이지 |
| `--per_page` &lt;num&gt; | 페이지당 데이터 수 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |
| `--csv` | csv 데이터 출력 |
| `--yml` | yml 데이터 출력 |


### x gt repo collaborator add

저장소 멤버 추가


- **예시**:

&lt;user&gt; 를 &lt;org&gt;/&lt;repo&gt; 멤버로 추가하고 권한을 push로 설정

```sh
x gt repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **사용법**:

```sh
x gt repo collaborator add [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 경로 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--permission`, `-p` | 멤버 권한 |
| `--repo`, `-r` | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo collaborator edit

저장소 멤버 권한 수정



::: danger
Gitee 인터페이스 제한으로 개인 권한은 수정할 수 없습니다
:::


- **예시**:

&lt;org&gt;/&lt;repo&gt; 멤버 &lt;user&gt; 의 권한을 push로 수정

```sh
x gt repo collaborator edit --repo <org>/<repo> --permission push <user>
```

- **사용법**:

```sh
x gt repo collaborator edit|ed [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 경로 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--permission`, `-p` &lt;pull,push,admin&gt; | 멤버 권한 |
| `--json`, `-j` | 원본 JSON 데이터 출력 |


### x gt repo collaborator rm

저장소 멤버 제거


- **사용법**:

```sh
x gt repo collaborator rm [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 경로 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--yes`, `-y` | 삭제 확인 알림 무시 |
