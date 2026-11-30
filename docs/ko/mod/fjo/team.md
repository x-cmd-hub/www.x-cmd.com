---
url: /ko/mod/fjo/team.md
---
# x fjo team

팀 관리

## 예시

코드에 접근할 수 있는 팀 생성

```sh
x fjo team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

팀의 저장소 나열

```sh
x fjo team repo ls --id <team_id>
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x fjo team ls](#x-fjo-team-ls) | 현재 사용자 또는 조직의 팀 목록 보기 |
| [x fjo team info](#x-fjo-team-info) | 이름으로 팀 정보 가져오기 |
| [x fjo team create](#x-fjo-team-create) | 팀을 만들려면 |
| [x fjo team edit](#x-fjo-team-edit) | 팀을 편집하려면 |
| [x fjo team rm](#x-fjo-team-rm) | 팀을 삭제하려면 |
| [x fjo team repo](#x-fjo-team-repo) | 조직 팀 저장소 관리 |
| [x fjo team member](#x-fjo-team-member) | 팀 멤버 관리 |


### x fjo team ls

현재 사용자 또는 조직의 팀 목록 보기


- **예시**:

현재 사용자의 팀 목록 보기

```sh
x fjo team ls
```

조직 &lt;org_path&gt;의 팀 목록 보기

```sh
x fjo team ls --org <org_path>
```

- **사용법**:

```sh
x fjo team ls
```

### x fjo team info

이름으로 팀 정보 가져오기


- **사용법**:

```sh
x fjo team info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 팀 ID |


### x fjo team create

팀을 만들려면


- **예시**:

코드에 접근할 수 있는 팀 만들기

```sh
x fjo team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

- **사용법**:

```sh
x fjo team create [OPTIONS] [FLAGS] <#1>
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


### x fjo team edit

팀을 편집하려면


- **사용법**:

```sh
x fjo team edit|ed [OPTIONS] [FLAGS] <#1>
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


### x fjo team rm

팀을 삭제하려면


- **사용법**:

```sh
x fjo team rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 팀 slug |


### x fjo team repo

조직 팀 저장소 관리


- **예시**:

팀의 저장소 목록 보기

```sh
x fjo team repo ls --id <team_id>
```

기존 저장소 &lt;repo&gt;를 팀에 추가하기

```sh
x fjo team repo add --org <org_path> --id <team_id> <repo>
```

- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x fjo team repo ls](#x-fjo-team-repo-ls) | 팀의 저장소 목록 보기 |
| [x fjo team repo add](#x-fjo-team-repo-add) | 기존 저장소를 팀에 추가하기 |
| [x fjo team repo rm](#x-fjo-team-repo-rm) | 저장소를 조직 팀에서 제거하기 |


### x fjo team repo ls

팀의 저장소 목록 보기


- **사용법**:

```sh
x fjo team repo ls
```

### x fjo team repo add

기존 저장소를 팀에 추가하기


- **예시**:

기존 저장소 &lt;repo&gt;를 팀에 추가하기

```sh
x fjo team repo add --org <org_path> --id <team_id> <repo>
```

- **사용법**:

```sh
x fjo team repo add <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 이름 |


### x fjo team repo rm

저장소를 조직 팀에서 제거하기


- **사용법**:

```sh
x fjo team repo rm <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 이름 |


### x fjo team member

팀 멤버 관리


- **하위 명령**:


| 이름 | 설명 |
| ------- | ------- |
| [x fjo team member ls](#x-fjo-team-member-ls) | 대화형 UI로 조직 멤버 표시하기 |
| [x fjo team member add](#x-fjo-team-member-add) | 팀 멤버 추가하기 |
| [x fjo team member info](#x-fjo-team-member-info) | 팀 멤버 정보 표시하기 |
| [x fjo team member rm](#x-fjo-team-member-rm) | 팀 멤버 제거하기 |


### x fjo team member ls

대화형 UI로 조직 멤버 표시하기


- **예시**:

대화형 UI로 모든 팀 멤버 목록 보기

```sh
x fjo team member ls --team x-cmd/yy
```

- **사용법**:

```sh
x fjo team member ls
```

### x fjo team member add

팀 멤버 추가하기


- **사용법**:

```sh
x fjo team member add <#1> <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 이름 |
| `#n` |  |


### x fjo team member info

팀 멤버 정보 표시하기


- **사용법**:

```sh
x fjo team member info <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 이름 |


### x fjo team member rm

팀 멤버 제거하기


- **사용법**:

```sh
x fjo team member rm <#1> <#n>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 이름 |
| `#n` |  |
