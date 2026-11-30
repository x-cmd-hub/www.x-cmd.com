---
url: /ko/mod/cb.md
---
# x cb

Codeberg를 위한 명령줄 동반자.


::: tip Codeberg 액세스 토큰 받기: https://codeberg.org/user/settings/applications
- 대화형 환경에서는 `x cb init` 로 설정을 초기화합니다. 설정은 로컬에 저장됩니다.
- `x cb --cfg token=<token>` 명령을 실행하여 액세스 토큰을 추가합니다.
:::


## 사용법

```sh
x cb [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | 현재 명령에서 사용하는 설정 파일 경로 |
| `--profile` &lt;name&gt; |  | 현재 명령에서 사용하는 설정 프로필의 이름 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--cur` | 현재 세션 기본값 관리 |
| `--cfg` | cb 설정 관리하기 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x cb ddgo](/ko/mod/cb/ddgo.md) | 키워드로 Duckduckgo에서 codeberg.org 관련 정보 검색하기 |
| [x cb repo](/ko/mod/cb/repo.md) | 저장소 관리 |
| [x cb issue](/ko/mod/cb/issue.md) | 저장소 이슈 관리 |
| [x cb user](/ko/mod/cb/user.md) | 사용자 관리 |
| [x cb org](/ko/mod/cb/org.md) | 조직 관리 |
| [x cb team](/ko/mod/cb/team.md) | 팀 관리 |
| [x cb notification](/ko/mod/cb/notification.md) | 알림 관리 |
| [x cb codeurl](/ko/mod/cb/codeurl.md) | Codeberg 소스 URL 가져오기 |
| [x cb avatar](/ko/mod/cb/avatar.md) | 사용자 주소록 관리 |
| [x cb init](/ko/mod/cb/init.md) | 대화형 모드로 설정을 초기화하기 |
| [x cb cl](/ko/mod/cb/cl.md) | `x cb repo clone` 의 단축형 |
| [x cb pr](/ko/mod/cb/pr.md) | 저장소 풀 리퀘스트 관리 |
