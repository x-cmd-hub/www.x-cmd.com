---
url: /ko/mod/gh.md
---
# x gh

명령줄에서 GitHub 작업을 관리합니다


::: tip GitHub 액세스 토큰 획득: https://github.com/settings/tokens
- 대화형 환경에서는 `x gh init` 로 설정을 초기화할 수 있습니다. 설정은 로컬에 저장됩니다.
- `x gh --cfg token=<token>` 명령을 실행하여 액세스 토큰을 추가할 수도 있습니다
:::


## 예시

현재 사용자 정보 가져오기

```sh
x gh user info
```

대화형 UI로 현재 사용자의 저장소를 표시

```sh
x gh repo app
```
## 소개



gh 모듈은 GitHub workflow를 관리하는 가볍고 효율적인 방법으로, x-cmd 팀이 GitHub CLI 모듈을 Shell과 AWK로 감싸고 GitHub API를 활용해 만들었습니다.


- x-cmd 안의 모듈 중 하나로, gh 모듈은 바로 쓸 수 있는 기능과 사용자 친화적인 명령줄 자동 완성을 제공합니다.
- gh 모듈 명령어의 설계는 x-cmd CLI의 원칙을 따르며, 다른 x-cmd CLI 도구들과 일관성을 유지합니다.
- x-cmd TUI 시스템을 활용해 일관되고 사용자 친화적인 명령줄 인터랙티브 인터페이스를 제공합니다.

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gh repo](/ko/mod/gh/repo.md) | 저장소 관리 |
| [x gh issue](/ko/mod/gh/issue.md) | 저장소 issue 관리 |
| [x gh pr](/ko/mod/gh/pr.md) | 저장소 pull request 관리 |
| [x gh action](/ko/mod/gh/action.md) | GitHub action 관리 |
| [x gh readme](/ko/mod/gh/readme.md) | readme 다운로드 |
| [x gh codeurl](/ko/mod/gh/codeurl.md) | GitHub 소스 URL 가져오기 |
| [x gh anyrun](/ko/mod/gh/anyrun.md) | GitHub Actions를 통한 서버리스 스크립트 실행기 |
| [x gh package](/ko/mod/gh/package.md) | GitHub packages 관리 |
| [x gh secret](/ko/mod/gh/secret.md) | GitHub secret 관리 |
| [x gh user](/ko/mod/gh/user.md) | 사용자 관리 |
| [x gh org](/ko/mod/gh/org.md) | 조직 관리 |
| [x gh team](/ko/mod/gh/team.md) | 팀 관리 |
| [x gh ddgo](/ko/mod/gh/ddgo.md) | DuckDuckGo를 사용해 GitHub 관련 정보 검색 |
| [x gh ddgoai](/ko/mod/gh/ddgoai.md) | DuckDuckGo와 AI 모듈을 사용해 GitHub 관련 정보를 검색하고 요약 |
| [x gh browse](/ko/mod/gh/browse.md) | 웹 브라우저에서 GitHub 소스 열기 |
| [x gh avatar](/ko/mod/gh/avatar.md) | 사용자 주소록 관리 |
| [x gh init](/ko/mod/gh/init.md) | 대화형 모드로 설정 초기화 |
| [x gh wf](/ko/mod/gh/wf.md) | `x gh action workflow` 의 축약 별칭 |
| [x gh run](/ko/mod/gh/run.md) | `x gh action run` 의 축약 별칭 |
| [x gh art](/ko/mod/gh/art.md) | `x gh action artifact` 의 축약 별칭 |
| [x gh notification](/ko/mod/gh/notification.md) | 알림 관리 |
| [x gh cl](/ko/mod/gh/cl.md) | `x gh repo clone` 의 축약 별칭 |
| [x gh search](/ko/mod/gh/search.md) | 저장소와 토픽 검색 |
