---
url: /ko/mod/gt.md
---
# x gt

명령줄에서 Gitee 작업 관리


::: tip Gitee 액세스 토큰 받기: https://gitee.com/profile/personal_access_tokens
- 대화형 환경에서는 `x gt init` 로 초기화할 수 있습니다. 설정은 로컬에 저장됩니다.
- `x gt --cfg token=<token>` 명령을 실행하여 액세스 토큰을 추가합니다.
:::


## 예시

현재 사용자 정보 가져오기

```sh
x gt user info
```

대화형 UI로 현재 사용자의 저장소 보기

```sh
x gt repo ls
```

릴리스 첨부 파일로 파일 업로드

```sh
x gt repo release attachment upload --repo <owner>/<repo> --release_id <release_id> <file_path>
```
## 소개



gt 모듈은 Gitee workflow를 관리하는 가볍고 효율적인 방법으로, x-cmd 팀이 Gitee CLI 모듈을 Shell과 AWK로 감싸고 Gitee API를 활용해 만들었습니다.


- x-cmd 안의 모듈 중 하나로, gt 모듈은 바로 쓸 수 있는 기능과 사용자 친화적인 명령줄 자동 완성을 제공합니다.
- gt 모듈 명령어의 설계는 x-cmd CLI의 원칙을 따르며, 다른 x-cmd CLI 도구들과 일관성을 유지합니다.
- x-cmd TUI 시스템을 활용해 일관되고 사용자 친화적인 명령줄 인터랙티브 인터페이스를 제공합니다.

## 사용법

```sh
x gt [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | 현재 명령이 사용하는 설정 파일의 경로 |
| `--profile` &lt;name&gt; |  | 현재 명령이 사용하는 설정 프로파일 이름 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--cur` | 현재 세션의 기본값 관리 |
| `--cfg` | gt 설정 관리 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gt repo](/ko/mod/gt/repo.md) | 저장소 관리 |
| [x gt user](/ko/mod/gt/user.md) | 사용자 관리 |
| [x gt org](/ko/mod/gt/org.md) | 조직 관리 |
| [x gt enterprise](/ko/mod/gt/enterprise.md) | 기업 관리 |
| [x gt issue](/ko/mod/gt/issue.md) | Issue 관리 |
| [x gt pr](/ko/mod/gt/pr.md) | Pull Request 관리 |
| [x gt notification](/ko/mod/gt/notification.md) | 알림 관리 |
| [x gt codeurl](/ko/mod/gt/codeurl.md) | Gitee 소스 URL 가져오기 |
| [x gt avatar](/ko/mod/gt/avatar.md) | 사용자 주소록 관리 |
| [x gt init](/ko/mod/gt/init.md) | 대화형 모드로 설정 초기화 |
| [x gt cl](/ko/mod/gt/cl.md) | `x gt repo clone` 의 축약형 |
