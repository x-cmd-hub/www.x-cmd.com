---
url: /ko/mod/tea/org.md
---
# x tea org

조직 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x tea org ls](#x-tea-org-ls) | 모든 조직 나열 |
| [x tea org info](#x-tea-org-info) | 조직 상세 정보 표시 |
| [x tea org member](#x-tea-org-member) | 조직 멤버십 관리 |
| [x tea org repo](#x-tea-org-repo) | 모든 저장소 나열 |


### x tea org ls

모든 조직 나열


- **사용법**:

```sh
x tea org ls
```

### x tea org info

조직 상세 정보 표시


- **예시**:

x-cmd 조직의 세부 정보 나열

```sh
x tea org info x-cmd
```

- **사용법**:

```sh
x tea org info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 조직 경로 |


### x tea org member

조직 멤버십 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x tea org member ls](#x-tea-org-member-ls) | 대화형 UI로 조직 멤버십 표시 |
| [x tea org member ll](#x-tea-org-member-ll) | 조직 멤버 나열 |
| [x tea org member rm](#x-tea-org-member-rm) | 조직 멤버십 제거 |


### x tea org member ls

대화형 UI로 조직 멤버십 표시


- **예시**:

대화형 UI로 모든 조직 멤버 나열

```sh
x tea org membership ls --org mnnnx
```

- **사용법**:

```sh
x tea org member|membership ls
```

### x tea org member ll

조직 멤버 나열


- **예시**:

터미널 표로 모든 조직 멤버 나열

```sh
x tea org membership ll --org mnnnx
```

- **사용법**:

```sh
x tea org member|membership ll
```

### x tea org member rm

조직 멤버십 제거


- **사용법**:

```sh
x tea org member|membership rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 로그인 경로 |


### x tea org repo

모든 저장소 나열


- **예시**:

대화형 UI로 조직의 모든 비공개 저장소 나열

```sh
x tea org repo ls x-cmd
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x tea org repo ls](#x-tea-org-repo-ls) | 대화형 UI로 조직 저장소 표시 |
| [x tea org repo ll](#x-tea-org-repo-ll) | 조직 저장소 나열 |
| [x tea org repo create](#x-tea-org-repo-create) | 조직에 저장소 생성 |


### x tea org repo ls

대화형 UI로 조직 저장소 표시


- **사용법**:

```sh
x tea org repo ls <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 조직 경로 |


### x tea org repo ll

조직 저장소 나열


- **사용법**:

```sh
x tea org repo ll <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 조직 경로 |


### x tea org repo create

조직에 저장소 생성


- **예시**:

&lt;org_path&gt; 조직에 &lt;repo_name&gt; 저장소 생성

```sh
x tea org repo create <org_path>/<repo_name>
```

&lt;org_path&gt; 조직에 &lt;repo_name&gt; 저장소 생성

```sh
x tea org repo create --org <org_path> <repo_name>
```

- **사용법**:

```sh
x tea org repo create <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 이름 |
