---
url: /ko/mod/fjo.md
---
# x fjo

명령줄에서 forgejo 작업을 관리


::: tip 대화형 환경에서는 `x fjo init`로 초기화할 수 있으며, 설정은 로컬에 저장됩니다
`x fjo --cfg token=<token>` 명령을 실행하여 액세스 토큰을 추가할 수도 있습니다
:::


## 사용법

```sh
x fjo [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | 현재 명령이 사용하는 구성 파일의 경로 |
| `--profile` &lt;name&gt; |  | 현재 명령이 사용하는 구성 프로필의 이름 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--cur` | 현재 세션 기본값 관리 |
| `--cfg` | fjo 설정 관리 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x fjo repo](/ko/mod/fjo/repo.md) | 저장소 관리 |
| [x fjo issue](/ko/mod/fjo/issue.md) | 저장소 이슈 관리 |
| [x fjo user](/ko/mod/fjo/user.md) | 사용자 관리 |
| [x fjo org](/ko/mod/fjo/org.md) | 조직 관리 |
| [x fjo team](/ko/mod/fjo/team.md) | 팀 관리 |
| [x fjo notification](/ko/mod/fjo/notification.md) | 알림 관리 |
| [x fjo avatar](/ko/mod/fjo/avatar.md) | 사용자 주소록 관리 |
| [x fjo init](/ko/mod/fjo/init.md) | 대화형 모드로 설정 초기화 |
| [x fjo cl](/ko/mod/fjo/cl.md) | `x fjo repo clone`의 단축형 |
| [x fjo pr](/ko/mod/fjo/pr.md) | 저장소 풀 리퀘스트 관리 |
