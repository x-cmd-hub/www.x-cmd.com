---
url: /ko/mod/gl.md
---
# x gl

명령줄에서 GitLab 작업을 관리하기


::: tip GitLab 액세스 토큰 가져오기: https://gitlab.com/-/profile/personal_access_tokens
- 대화형 환경에서는 `x gl --init` 로 설정을 초기화할 수 있습니다. 설정은 로컬에 저장됩니다.
- `x gl --cfg token=<token>` 명령을 실행하여 액세스 토큰을 추가합니다.
:::


## 사용법

```sh
x gl [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | 현재 명령에서 사용하는 설정 파일의 경로 |
| `--profile` &lt;name&gt; |  | 현재 명령에서 사용하는 설정 프로파일 이름 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--cur` | 현재 세션의 기본값 관리 |
| `--cfg` | gl 설정 관리 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gl repo](/ko/mod/gl/repo.md) | 저장소 관리 |
| [x gl issue](/ko/mod/gl/issue.md) | 이슈 관리 |
| [x gl user](/ko/mod/gl/user.md) | 사용자 관리 |
| [x gl group](/ko/mod/gl/group.md) | 그룹 관리 |
| [x gl deploy](/ko/mod/gl/deploy.md) | 배포 관리 |
| [x gl snippet](/ko/mod/gl/snippet.md) | 스니펫 관리 |
| [x gl subgroup](/ko/mod/gl/subgroup.md) | 하위 그룹 관리 |
| [x gl avatar](/ko/mod/gl/avatar.md) | 사용자 주소록 관리 |
| [x gl codeurl](/ko/mod/gl/codeurl.md) | GitLab 소스 URL 가져오기 |
| [x gl init](/ko/mod/gl/init.md) | 대화형 모드로 설정 초기화 |
| [x gl cl](/ko/mod/gl/cl.md) | `x gl repo clone` 의 단축 별칭 |
| [x gl ddgo](/ko/mod/gl/ddgo.md) | DuckDuckGo를 사용하여 GitLab 관련 정보 검색 |
| [x gl mr](/ko/mod/gl/mr.md) | `x gl repo mr` 의 단축 별칭 |
