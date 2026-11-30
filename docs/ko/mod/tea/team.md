---
url: /ko/mod/tea/team.md
---
# x tea team

팀 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x tea team ls](#x-tea-team-ls) | 현재 사용자 또는 조직의 팀 나열 |
| [x tea team info](#x-tea-team-info) | 이름으로 팀 정보 가져오기 |
| [x tea team create](#x-tea-team-create) | 팀 만들기 |
| [x tea team edit](#x-tea-team-edit) | 팀 편집 |
| [x tea team rm](#x-tea-team-rm) | 팀 삭제 |
| [x tea team repo](#x-tea-team-repo) | 조직 팀 저장소 관리 |
| [x tea team member](#x-tea-team-member) | 팀 멤버 관리 |


### x tea team ls

현재 사용자 또는 조직의 팀 나열


- **예시**:

현재 사용자의 팀 나열

```sh
x tea team ls
```

&lt;org_path&gt; 조직의 팀 나열

```sh
x tea team ls --org <org_path>
```

- **사용법**:

```sh
x tea team ls
```

### x tea team info

이름으로 팀 정보 가져오기


- **사용법**:

```sh
x tea team info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 팀 ID |


### x tea team create

팀 만들기


- **예시**:

코드에 액세스할 수 있는 팀 만들기

```sh
x tea team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

- **사용법**:

```sh
x tea team create [OPTIONS] [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 팀 이름 |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--units` &lt;units&gt; |  | 저장소 섹션에 대한 액세스 허용 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--org` &lt;path&gt; | 조직 경로 |
| `--description` &lt;desc&gt; | 팀 설명 |
| `--units_map` &lt;json&gt; | 저장소 섹션에 해당하는 권한 (--units 매개변수) |
| `--permission` &lt;permission&gt; | 팀 액세스 권한 |
| `--can_create_org_repo` | 구성원이 조직에서 새 저장소를 만들 수 있음 |
| `--includes_all_repositories` | 팀은 모든 저장소에 액세스할 수 있음 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x tea team edit

팀 편집


- **사용법**:

```sh
x tea team edit|ed [OPTIONS] [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 팀 ID |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--units` &lt;units&gt; |  | 저장소 섹션에 대한 액세스 허용 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--name` &lt;name&gt; | 팀 이름 |
| `--description` &lt;desc&gt; | 팀 설명 |
| `--units_map` &lt;json&gt; | 저장소 섹션에 해당하는 권한 (--units 매개변수) |
| `--permission` &lt;permission&gt; | 팀 액세스 권한 |
| `--can_create_org_repo` | 구성원이 조직에서 새 저장소를 만들 수 있음 |
| `--includes_all_repositories` | 팀은 모든 저장소에 액세스할 수 있음 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x tea team rm

팀 삭제


- **사용법**:

```sh
x tea team rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 팀 slug |


### x tea team repo

조직 팀 저장소 관리


- **예시**:

팀의 저장소 나열

```sh
x tea team repo ls --id <team_id>
```

기존 저장소 &lt;repo&gt;를 팀에 추가

```sh
x tea team repo add --org <org_path> --id <team_id> <repo>
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x tea team repo ls](#x-tea-team-repo-ls) | 팀의 저장소 나열 |
| [x tea team repo add](#x-tea-team-repo-add) | 기존 저장소를 팀에 추가 |
| [x tea team repo rm](#x-tea-team-repo-rm) | 조직 팀에서 저장소 제거 |


### x tea team repo ls

팀의 저장소 나열


- **사용법**:

```sh
x tea team repo ls
```

### x tea team repo add

기존 저장소를 팀에 추가


- **예시**:

기존 저장소 &lt;repo&gt;를 팀에 추가

```sh
x tea team repo add --org <org_path> --id <team_id> <repo>
```

- **사용법**:

```sh
x tea team repo add <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 이름 |


### x tea team repo rm

조직 팀에서 저장소 제거


- **사용법**:

```sh
x tea team repo rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 이름 |


### x tea team member

팀 멤버 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x tea team member ls](#x-tea-team-member-ls) | 대화형 UI로 조직 멤버 표시 |
| [x tea team member add](#x-tea-team-member-add) | 팀 멤버 추가 |
| [x tea team member info](#x-tea-team-member-info) | 팀 멤버 정보 표시 |
| [x tea team member rm](#x-tea-team-member-rm) | 팀 멤버 제거 |


### x tea team member ls

대화형 UI로 조직 멤버 표시


- **예시**:

대화형 UI로 모든 멤버 나열

```sh
x tea team member ls --team x-cmd/yy
```

- **사용법**:

```sh
x tea team member ls
```

### x tea team member add

팀 멤버 추가


- **사용법**:

```sh
x tea team member add <#1> <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 이름 |
| `#n` |  |


### x tea team member info

팀 멤버 정보 표시


- **사용법**:

```sh
x tea team member info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 이름 |


### x tea team member rm

팀 멤버 제거


- **사용법**:

```sh
x tea team member rm <#1> <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 이름 |
| `#n` |  |
