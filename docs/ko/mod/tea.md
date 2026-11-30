---
url: /ko/mod/tea.md
---
# x tea

명령줄에서 gitea 작업을 관리


::: tip gitea 액세스 토큰 받기: https://gitea.com/user/settings/applications
- 대화형 환경에서는 `x tea init` 로 설정을 초기화할 수 있습니다. 설정은 로컬에 저장됩니다
- `x tea --cfg token=<token>` 명령을 실행하여 액세스 토큰을 추가할 수도 있습니다
:::


## 사용법

```sh
x tea [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | 현재 명령이 사용하는 설정 파일 경로 |
| `--profile` &lt;name&gt; |  | 현재 명령이 사용하는 설정 프로필 이름 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--cur` | 현재 세션 기본값 관리 |
| `--cfg` | tea 설정 관리 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x tea ddgo](/ko/mod/tea/ddgo.md) | 키워드로 Duckduckgo에서 gitea.com 관련 정보 검색 |
| [x tea repo](/ko/mod/tea/repo.md) | 저장소 관리 |
| [x tea issue](/ko/mod/tea/issue.md) | 저장소 이슈 관리 |
| [x tea user](/ko/mod/tea/user.md) | 사용자 관리 |
| [x tea org](/ko/mod/tea/org.md) | 조직 관리 |
| [x tea team](/ko/mod/tea/team.md) | 팀 관리 |
| [x tea notification](/ko/mod/tea/notification.md) | 알림 관리 |
| [x tea avatar](/ko/mod/tea/avatar.md) | 사용자 주소록 관리 |
| [x tea init](/ko/mod/tea/init.md) | 대화형 모드로 설정 초기화 |
| [x tea cl](/ko/mod/tea/cl.md) | `x tea repo clone` 의 축약형 |
