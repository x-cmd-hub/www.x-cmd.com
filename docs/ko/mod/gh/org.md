---
url: /ko/mod/gh/org.md
---
# x gh org

조직 관리

## 예시

사용자가 속한 모든 조직 나열

```sh
x gh org ls
```

&lt;user&gt; 멤버를 &lt;org&gt; 에 추가하고 관리자 권한을 부여

```sh
x gh org membership add --org <org> --role admin <user>
```

대화형 UI로 조직의 모든 공개 저장소 나열

```sh
x gh org repo ls --type public x-cmd
```

&lt;org_path&gt; 조직에 &lt;repo_name&gt; 저장소 생성

```sh
x gh org repo create <org_path>/<repo_name>
```

x-cmd 조직에서 라벨이 "bug" 인 닫힌 issue 보기

```sh
x gh org issue --labels bug --state closed --org x-cmd
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gh org ls](#x-gh-org-ls) | 모든 조직 목록 |
| [x gh org info](#x-gh-org-info) | 조직 정보 표시 |
| [x gh org membership](#x-gh-org-membership) | 조직 멤버 관리 |
| [x gh org repo](#x-gh-org-repo) | 조직 저장소 관리 |
| [x gh org issue](#x-gh-org-issue) | 조직 issue 목록 |
| [x gh org apply](#x-gh-org-apply) | 선언적 설정으로 조직 관리 |


### x gh org ls

모든 조직 목록


- **예시**:

사용자가 속한 모든 조직 목록

```sh
x gh org ls
```

&lt;user&gt; 가 속한 모든 조직 목록

```sh
x gh org ls --user <user>
```

- **사용법**:

```sh
x gh org ls
```

### x gh org info

조직 정보 표시


- **예시**:

x-cmd 조직에 대한 정보 보기

```sh
x gh org info x-cmd
```

- **사용법**:

```sh
x gh org info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 조직 경로 |


### x gh org membership

조직 멤버 관리


- **예시**:

대화형 UI로 모든 조직 구성원 나열

```sh
x gh org membership ls --org x-cmd
```

&lt;org&gt; 에 &lt;user&gt; 멤버를 추가하고 관리자 권한을 부여

```sh
x gh org membership add --org <org> --role admin <user>
```

조직 &lt;org&gt; 에서 &lt;user&gt; 멤버 제거

```sh
x gh org membership rm --org <org> <user>
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gh org membership ls](#x-gh-org-membership-ls) | 대화형 UI로 조직 멤버십 표시 |
| [x gh org membership ll](#x-gh-org-membership-ll) | 조직 구성원 목록 |
| [x gh org membership add](#x-gh-org-membership-add) | 조직에 구성원 추가 |
| [x gh org membership edit](#x-gh-org-membership-edit) | 조직 멤버 역할 갱신 |
| [x gh org membership info](#x-gh-org-membership-info) | 팀 멤버십 정보 표시 |
| [x gh org membership rm](#x-gh-org-membership-rm) | 조직에서 구성원 삭제 |


### x gh org membership ls

대화형 UI로 조직 멤버십 표시


- **예시**:

대화형 UI를 사용해 x-cmd 조직의 모든 구성원 나열

```sh
x gh org membership ls --org x-cmd
```

- **사용법**:

```sh
x gh org membership|member ls
```

### x gh org membership ll

조직 구성원 목록


- **예시**:

터미널 테이블로 x-cmd 조직의 모든 구성원 나열

```sh
x gh org membership ll --org x-cmd
```

- **사용법**:

```sh
x gh org membership|member ll
```

### x gh org membership add

조직에 구성원 추가


- **예시**:

&lt;org&gt; 에 &lt;user&gt; 멤버 추가

```sh
x gh org membership add --org <org> <user>
```

&lt;org&gt; 에 &lt;user&gt; 멤버를 추가하고 관리자 권한을 부여

```sh
x gh org membership add --org <org> --role admin <user>
```

- **사용법**:

```sh
x gh org membership|member add <#n> <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#n` | 사용자 로그인 경로 |
| `#1` | 사용자 로그인 경로 |


### x gh org membership edit

조직 멤버 역할 갱신


- **예시**:

조직 &lt;org&gt; 에서 &lt;user&gt; 멤버를 관리자 권한으로 변경

```sh
x gh org membership edit --org <org> --role admin <user>
```

- **사용법**:

```sh
x gh org membership|member edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 경로 |


### x gh org membership info

팀 멤버십 정보 표시


- **예시**:

조직 &lt;org&gt; 에서 &lt;user&gt; 멤버 정보 보기

```sh
x gh org membership info --org <org> <user>
```

- **사용법**:

```sh
x gh org membership|member info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 경로 |


### x gh org membership rm

조직에서 구성원 삭제


- **예시**:

조직 &lt;org&gt; 에서 &lt;user&gt; 멤버 제거

```sh
x gh org membership rm --org <org> <user>
```

- **사용법**:

```sh
x gh org membership|member rm <#1> <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 경로 |
| `#n` | 사용자 로그인 경로 |


### x gh org repo

조직 저장소 관리


- **예시**:

조직 &lt;org_path&gt; 에 &lt;repo_name&gt; 저장소 만들기

```sh
x gh org repo create <org_path>/<repo_name>
```

x-cmd 저장소를 비공개 저장소로 변경

```sh
x gh org repo edit --access private x-cmd/x-cmd
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gh org repo ls](#x-gh-org-repo-ls) | 대화형 UI로 조직 저장소 표시 |
| [x gh org repo ll](#x-gh-org-repo-ll) | 조직 저장소 목록 |
| [x gh org repo create](#x-gh-org-repo-create) | 조직 저장소 만들기 |
| [x gh org repo edit](#x-gh-org-repo-edit) | 조직 저장소 설정 편집 |


### x gh org repo ls

대화형 UI로 조직 저장소 표시



::: tip `--type` 은 지정된 유형의 저장소를 반환합니다:
* forks: 포크 유형의 저장소를 반환
* sources: 포크 유형을 제외한 자체 소스 저장소를 반환
* member: 멤버로 참여한 저장소를 반환
:::


- **예시**:

대화형 UI로 조직의 모든 공개 저장소 나열

```sh
x gh org repo ls --type public x-cmd
```

- **사용법**:

```sh
x gh org repo ls <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 조직 경로 |


### x gh org repo ll

조직 저장소 목록



::: tip `--type` 은 지정된 유형의 저장소를 반환합니다:
* forks: 포크 유형의 저장소를 반환
* sources: 포크 유형을 제외한 자체 소스 저장소를 반환
* member: 멤버로 참여한 저장소를 반환
:::


- **예시**:

표로 조직의 모든 공개 저장소 나열

```sh
x gh org repo ll --type public x-cmd
```

- **사용법**:

```sh
x gh org repo ll <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 조직 경로 |


### x gh org repo create

조직 저장소 만들기


- **예시**:

조직 &lt;org_path&gt; 에 &lt;repo_name&gt; 저장소 만들기

```sh
x gh org repo create <org_path>/<repo_name>
```

조직 &lt;org_path&gt; 에 &lt;repo_name&gt; 저장소 만들기

```sh
x gh org repo create --org <org_path> <repo_name>
```

- **사용법**:

```sh
x gh org repo create <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 이름 |


### x gh org repo edit

조직 저장소 설정 편집


- **예시**:

x-cmd 저장소를 비공개 저장소로 변경

```sh
x gh org repo edit --access private x-cmd/x-cmd
```

저장소 "x-cmd" 의 이름을 "myrepo" (으)로 변경

```sh
x gh org repo edit --name myrepo x-cmd/x-cmd
```

- **사용법**:

```sh
x gh org repo edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | '&lt;소유자 경로&gt;/&lt;저장소 경로&gt;' |


### x gh org issue

조직 issue 목록


- **예시**:

x-cmd 조직의 issue 목록

```sh
x gh org issue --org x-cmd
```

x-cmd 조직에서 라벨 "bug" 이 붙은 닫힌 issue 보기

```sh
x gh org issue --labels bug --state closed --org x-cmd
```

- **사용법**:

```sh
x gh org issue
```

### x gh org apply

선언적 설정으로 조직 관리


- **예시**:

선언 파일 org.yml 로 조직을 관리

```sh
x gh org apply ./org.yml
```

선언 파일 org.yml 로 조직을 관리하고 설정에 있는 사용자 'bot' 의 별칭 이름을 'x-cmd-bot' (으)로 교체

```sh
x gh org apply ./org.yml bot=x-cmd-bot
```

표준 입력의 선언 설정 데이터로 조직 관리

```sh
cat ./org.yml | x gh org apply -
```

- **사용법**:

```sh
x gh org apply <#1> <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 선언 파일 경로(yml, json), stdin '-' |
| `#n` | 별칭 교체 목록 |
