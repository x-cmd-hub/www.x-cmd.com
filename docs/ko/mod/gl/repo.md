---
url: /ko/mod/gl/repo.md
---
# x gl repo

저장소 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gl repo ls](#x-gl-repo-ls) | 소유자의 저장소 목록 표시 |
| [x gl repo export](#x-gl-repo-export) | 저장소의 CSV 데이터 내보내기 |
| [x gl repo create](#x-gl-repo-create) | 저장소 생성 |
| [x gl repo edit](#x-gl-repo-edit) | 저장소 설정 구성 |
| [x gl repo cl](#x-gl-repo-cl) | Gitlab에서 저장소 복제 |
| [x gl repo member](/ko/mod/gl/repo-member.md) | 저장소 멤버 관리 |
| [x gl repo release](/ko/mod/gl/repo-release.md) | 저장소 릴리스 관리 |
| [x gl repo mr](/ko/mod/gl/repo-mr.md) | 저장소 머지 요청 관리 |
| [x gl repo hook](/ko/mod/gl/repo-hook.md) | 저장소 훅 관리 |
| [x gl repo rename](#x-gl-repo-rename) | 저장소 이름 변경 |
| [x gl repo apply](#x-gl-repo-apply) | 구성 선언으로 저장소 관리 |
| [x gl repo branch](/ko/mod/gl/repo-branch.md) | 저장소 브랜치 관리 |
| [x gl repo info](#x-gl-repo-info) | 저장소의 상세 정보 표시 |
| [x gl repo rm](#x-gl-repo-rm) | 저장소 제거 |
| [x gl repo tag](/ko/mod/gl/repo-tag.md) | 저장소 태그 관리 |
| [x gl repo label](/ko/mod/gl/repo-label.md) | 저장소 라벨 관리 |


### x gl repo ls

소유자의 저장소 목록 표시


- **사용법**:

```sh
x gl repo ls [OPTIONS] [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 소유자 경로 (기본값은 현재 사용자) |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--visibility` |  | 저장소 가시성 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--owned` | 사용자 소유 |
| `--page` | 대상 페이지 |
| `--per_page` | 페이지당 데이터 수 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo export

저장소의 CSV 데이터 내보내기


- **사용법**:

```sh
x gl repo export [OPTIONS] [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 사용자 경로 (기본값은 인증된 사용자) |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--visibility` |  | 저장소 가시성 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--owned` | 사용자 소유 |


### x gl repo create

저장소 생성


- **예시**:

현재 사용자를 위한 공개 &lt;repo_name&gt; 저장소 생성

```sh
x gl repo create --visibility public <repo_name>
```

&lt;group_path&gt; 그룹용 &lt;repo_name&gt; 저장소 생성

```sh
x gl repo create --group <group_path> <repo_name>
```

&lt;group_path&gt; 그룹용 &lt;repo_name&gt; 저장소 생성

```sh
x gl repo create <group_path>/<repo_name>
```

- **사용법**:

```sh
x gl repo create [OPTIONS] [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 저장소 이름 |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--visibility` &lt;level&gt; |  | 저장소 가시성 수준 보기 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `-p`, `--path` &lt;path&gt; | 저장소 경로 |
| `--group`, `-g` &lt;group_path&#124;.id=group_id&gt; | 새 저장소의 네임스페이스 또는 .id=네임스페이스 ID |
| `--default_branch` &lt;branch&gt; | 프로젝트의 기본 브랜치 |
| `--tag_list` &lt;tag1,tag2&gt; | 프로젝트의 태그 목록 |
| `--description` &lt;str&gt; | 프로젝트 설명 |
| `--ci_config_path` &lt;path&gt; | CI 구성 파일 경로 |
| `--initialize_with_readme` &lt;path&gt; | README.md 파일만 있는 Git 저장소를 생성할지 여부 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo edit

저장소 설정 구성


- **사용법**:

```sh
x gl repo edit|ed [OPTIONS] [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |


- **옵션**:


| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--visibility` |  | 저장소 가시성 수준 보기 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--tag_list` &lt;tag1,tag2&gt; | 저장소의 태그 목록 |
| `--description` | 저장소 간단 설명 |
| `--default_branch` | 기본 브랜치 이름 |
| `--name` | 저장소 이름 |
| `-p`, `--path` | 이 저장소의 사용자 지정 저장소 이름 |
| `-ci_config_path` | CI 구성 파일 경로 |
| `--yes`, `-y` | 삭제 확인 프롬프트 무시 |
| `--json`, `-j` | 원시 JSON 데이터 출력 |


### x gl repo cl

Gitlab에서 저장소 복제


- **사용법**:

```sh
x gl repo cl|clone <#1> <#2>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt;/&lt;repoPath&gt; (기본 ownerPath: 현재 사용자) |
| `#2` | 디렉터리 |


### x gl repo rename

저장소 이름 변경


- **사용법**:

```sh
x gl repo rename [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | 새 저장소 이름 |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--yes`, `-y` | 이름 변경 확인 프롬프트 무시 |


### x gl repo apply

구성 선언으로 저장소 관리


- **사용법**:

```sh
x gl repo apply
```

### x gl repo info

저장소의 상세 정보 표시


- **사용법**:

```sh
x gl repo info [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--license` | 프로젝트 라이선스 데이터 포함 |
| `--statistics` | 프로젝트 통계를 포함합니다. Reporter 이상의 역할을 가진 멤버만 사용할 수 있습니다 |
| `--with_custom_attributes` | 응답에 사용자 지정 속성을 포함합니다. (관리자 전용) |


### x gl repo rm

저장소 제거


- **사용법**:

```sh
x gl repo rm [FLAGS] <#1>
```

- **인자**:


| 인자 | 설명 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; 또는 .id=&lt;repo_id&gt; |


- **플래그**:


| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--yes`, `-y` | 삭제 확인 프롬프트 무시 |
