---
url: /ko/mod/gh/team.md
---
# x gh team

팀 관리

## 예시

현재 사용자의 팀 목록

```sh
x gh team ls
```

&lt;org_path&gt; 조직의 팀 목록

```sh
x gh team ls --org <org_path>
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gh team ls](#x-gh-team-ls) | 현재 사용자 또는 조직의 팀 목록 |
| [x gh team info](#x-gh-team-info) | 이름으로 팀 정보 가져오기 |
| [x gh team create](#x-gh-team-create) | 팀 만들기 |
| [x gh team edit](#x-gh-team-edit) | 팀 수정 |
| [x gh team rm](#x-gh-team-rm) | 팀 삭제 |
| [x gh team child](#x-gh-team-child) | 지정된 팀의 하위 팀 목록 |
| [x gh team repo](#x-gh-team-repo) | 조직 팀 저장소 관리 |


### x gh team ls

현재 사용자 또는 조직의 팀 목록


- **예시**:

현재 사용자의 팀 목록

```sh
x gh team ls
```

&lt;org_path&gt; 조직의 팀 목록

```sh
x gh team ls --org <org_path>
```

- **사용법**:

```sh
x gh team ls
```

### x gh team info

이름으로 팀 정보 가져오기


- **사용법**:

```sh
x gh team info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 팀 슬러그 |


### x gh team create

팀 만들기


- **사용법**:

```sh
x gh team create <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 팀 이름 |


### x gh team edit

팀 수정


- **사용법**:

```sh
x gh team edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 수정할 팀 슬러그 |


### x gh team rm

팀 삭제


- **사용법**:

```sh
x gh team rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 팀 슬러그 |


### x gh team child

지정된 팀의 하위 팀 목록


- **사용법**:

```sh
x gh team child <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 팀 슬러그 |


### x gh team repo

조직 팀 저장소 관리


- **예시**:

인증된 사용자에게 표시되는 팀 저장소 목록

```sh
x gh team repo ls --org <org_path> --team <team_slug>
```

기존 저장소 &lt;repo_1&gt; &lt;repo_2&gt; 를 팀에 추가

```sh
x gh team repo add --org <org_path> --team <team_slug> <repo_1> <repo_2>
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x gh team repo ls](#x-gh-team-repo-ls) | 인증된 사용자에게 표시되는 팀 저장소 목록 |
| [x gh team repo check](#x-gh-team-repo-check) | 팀에 저장소 권한이 있는지 확인 |
| [x gh team repo add](#x-gh-team-repo-add) | 기존 저장소를 팀에 추가 |
| [x gh team repo edit](#x-gh-team-repo-edit) | 저장소에 대한 팀 권한 업데이트 |
| [x gh team repo rm](#x-gh-team-repo-rm) | 조직 팀에서 저장소 제거 |


### x gh team repo ls

인증된 사용자에게 표시되는 팀 저장소 목록


- **사용법**:

```sh
x gh team repo ls
```

### x gh team repo check

팀에 저장소 권한이 있는지 확인


- **사용법**:

```sh
x gh team repo check <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | '저장소 이름' |


### x gh team repo add

기존 저장소를 팀에 추가


- **예시**:

기존 저장소 &lt;repo_1&gt; &lt;repo_2&gt; 를 팀에 추가

```sh
x gh team repo add --org <org_path> --team <team_slug> <repo_1> <repo_2>
```

- **사용법**:

```sh
x gh team repo add <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | '저장소 이름' |


### x gh team repo edit

저장소에 대한 팀 권한 업데이트


- **사용법**:

```sh
x gh team repo edit|ed <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | '저장소 이름' |


### x gh team repo rm

조직 팀에서 저장소 제거


- **사용법**:

```sh
x gh team repo rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | '저장소 이름' |
