---
url: /ko/mod/cb/org.md
---
# x cb org

조직 관리

## 예시

사용자가 속한 모든 조직 나열하기

```sh
x cb org ls
```

대화형 UI로 모든 조직 구성원 나열하기

```sh
x cb org membership ls --org x-cmd
```

&lt;org_path&gt; 조직에 &lt;repo_name&gt; 저장소 생성하기

```sh
x cb org repo create <org_path>/<repo_name>
```

대화형 UI로 조직 하위의 모든 저장소 나열하기

```sh
x cb org repo ls x-cmd
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x cb org ls](#x-cb-org-ls) | 모든 조직 나열 |
| [x cb org info](#x-cb-org-info) | 조직 정보 표시 |
| [x cb org member](#x-cb-org-member) | 조직 멤버 관리 |
| [x cb org repo](#x-cb-org-repo) | 조직 저장소 관리 |


### x cb org ls

모든 조직 나열


- **예시**:

사용자가 참여한 모든 조직 나열

```sh
x cb org ls
```

사용자 &lt;user&gt;가 참여한 모든 조직 나열

```sh
x cb org ls --user <user>
```

- **사용법**:

```sh
x cb org ls
```

### x cb org info

조직 정보 표시


- **예시**:

x-cmd 조직의 세부 정보 나열

```sh
x cb org info x-cmd
```

- **사용법**:

```sh
x cb org info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 조직 경로 |


### x cb org member

조직 멤버 관리


- **예시**:

대화형 UI로 모든 조직 멤버 나열

```sh
x cb org membership ls --org x-cmd
```

조직 &lt;org&gt;에서 멤버 &lt;user&gt; 제거

```sh
x cb org membership rm --org <org> <user>
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x cb org member ls](#x-cb-org-member-ls) | 대화형 UI로 조직 멤버십 표시 |
| [x cb org member ll](#x-cb-org-member-ll) | 조직 멤버 나열 |
| [x cb org member rm](#x-cb-org-member-rm) | 조직 멤버십 제거 |


### x cb org member ls

대화형 UI로 조직 멤버십 표시


- **예시**:

대화형 UI를 사용해 x-cmd 조직의 모든 멤버 나열

```sh
x cb org membership ls --org x-cmd
```

- **사용법**:

```sh
x cb org member|membership ls
```

### x cb org member ll

조직 멤버 나열


- **예시**:

터미널 테이블을 사용해 x-cmd 조직의 모든 멤버 나열

```sh
x fjo org membership ll --org x-cmd
```

- **사용법**:

```sh
x cb org member|membership ll
```

### x cb org member rm

조직 멤버십 제거


- **예시**:

조직 &lt;org&gt;에서 멤버 &lt;user&gt; 제거

```sh
x cb org membership rm --org <org> <user>
```

- **사용법**:

```sh
x cb org member|membership rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 경로 |


### x cb org repo

조직 저장소 관리


- **예시**:

조직 &lt;org_path&gt;에 &lt;repo_name&gt; 저장소 생성

```sh
x cb org repo create <org_path>/<repo_name>
```

x-cmd 저장소를 비공개 저장소로 변경

```sh
x cb org repo edit --access private x-cmd/x-cmd
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x cb org repo ls](#x-cb-org-repo-ls) | 대화형 UI로 조직 저장소 표시 |
| [x cb org repo ll](#x-cb-org-repo-ll) | 조직 저장소 나열 |
| [x cb org repo create](#x-cb-org-repo-create) | 조직 저장소 생성 |
| [x cb org repo edit](#x-cb-org-repo-edit) | 조직 저장소 설정 편집 |


### x cb org repo ls

대화형 UI로 조직 저장소 표시


- **예시**:

대화형 UI로 조직 아래의 모든 저장소 나열

```sh
x cb org repo ls x-cmd
```

- **사용법**:

```sh
x cb org repo ls <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 조직 경로 |


### x cb org repo ll

조직 저장소 나열


- **예시**:

테이블로 조직 아래의 모든 저장소 나열

```sh
x cb org repo ll x-cmd
```

- **사용법**:

```sh
x cb org repo ll <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 조직 경로 |


### x cb org repo create

조직 저장소 생성


- **예시**:

조직 &lt;org_path&gt;에 &lt;repo_name&gt; 저장소 생성

```sh
x cb org repo create <org_path>/<repo_name>
```

조직 &lt;org_path&gt;에 &lt;repo_name&gt; 저장소 생성

```sh
x cb org repo create --org <org_path> <repo_name>
```

- **사용법**:

```sh
x cb org repo create <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 이름 |


### x cb org repo edit

조직 저장소 설정 편집


- **예시**:

x-cmd 저장소를 비공개 저장소로 변경

```sh
x cb org repo edit --access private x-cmd/x-cmd
```

저장소 "x-cmd"의 이름을 "myrepo"로 변경

```sh
x cb org repo edit --name myrepo x-cmd/x-cmd
```

- **사용법**:

```sh
x cb org repo edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;소유자 경로&gt;/&lt;저장소 경로&gt; |
