---
url: /ko/mod/git.md
---
# x git

Git 분산 버전 관리 시스템을 위한 강화 모듈.

브랜치 관리, 설정 관리, 부분 저장소 관리, 동기화 작업 등의 강화 기능을 제공하며,

GitHub/GitLab 등 플랫폼과의 통합 기능도 지원합니다.



**주요 특징:**
- 빠른 클론: :gh/:gt/:gl 축약형을 지원하고 소유자 자동 완성
- 브랜치 강화: 브랜치 생성, 복사, 삭제를 빠르게 수행
- 부분 저장소: 대용량 저장소의 sparse-checkout 관리
- 일괄 작업: 여러 저장소에 대해 push/pull/track 일괄 실행
- 서비스 제공자: 중국 네트워크에 최적화된 프록시 설정


::: tip **클론 단축키:**
- `x git clone :gh/user/repo` → GitHub 저장소 클론
- `x git clone :gt/user/repo` → Gitee 저장소 클론
- `x git clone repo` → 기본 소유자로 클론



**cl 과 clone 의 차이:**
- `cl`: 경량 클론, LFS 대용량 파일을 건너뛰어 빠르게 살펴보기에 적합
- `clone`: 모든 옵션을 지원하는 완전 클론, 클론 후 gitconfig를 자동 적용



**자주 쓰는 단축키:**
- `x git a` = `git add .`
- `x git ac "msg"` = `git add . && git commit -m`
- `x git ss` = `git status -s`
- `x git ci` = 강화된 commit 명령
- `x git pp` = `git pull && git push`
:::


## 예시

예: GitHub 저장소 클론(:gh 단축키 사용)

```sh
x git clone :gh/x-cmd/x-cmd
```

예: Gitee 저장소 클론(:gt 단축키 사용)

```sh
x git clone :gt/x-cmd/x-cmd
```

예: 경량 클론, LFS 대용량 파일을 건너뜀

```sh
x git cl :gh/x-cmd/x-cmd
```

예: 워킹 트리 상태 표시

```sh
x git status
```

예: 모든 파일을 추가하고 커밋

```sh
x git a && x git ac 'fix: bug'
```

예: 모든 브랜치 나열

```sh
x git branch ls
```

예: 스파스 클론, 최상위 디렉터리만 내려받음

```sh
x git part clone :gh/x-cmd/x-cmd
```

예: 중국 네트워크 최적화를 위한 프록시 설정

```sh
x git sp setup localhost:9999
```
## 소개



git 모듈은 git 명령어 위에 만들어졌으며, 명령줄에서 git을 쓸 때의 사용 경험을 개선하기 위해 확장 기능을 제공하려고 합니다.


- **호환성**: git 모듈은 git 명령어의 사용법을 그대로 물려받아 기본 git 명령어 체계와의 호환성을 지킵니다.
- **편리함**: 단순하고 읽기 좋게 설계한 추가 명령어를 인터랙티브 터미널의 자동 완성 기능과 함께 제공해, 사용자가 복잡한 일반 작업을 쉽게 수행하고 정보를 찾을 수 있게 합니다.

## 사용법

```sh
x git [OPTIONS] [FLAGS] [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `git` 명령과 옵션을 확장합니다 |


## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `-C` &lt;path&gt; |  | 지정된 경로에서 git를 시작한 것처럼 실행 |
| `-c` &lt;name=value&gt; |  | 구성 매개변수를 명령에 전달 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--paginate`, `-p` | 출력을 페이저로 전달 |
| `--no-pager`, `-P` | 출력을 페이저로 전달하지 않음 |
| `--no-replace-objects` | 치환 ref 로 git 객체를 대체하지 않음 |
| `--bare` | $PWD 를 저장소로 사용 |
| `--version` | 버전 정보 표시 |
| `--man-path` | 이 버전 Git의 매뉴얼 경로를 출력하고 종료 |
| `--info-path` | 설치된 info 파일 경로를 출력하고 종료 |
| `--help`, `-h` | 도움말 메시지 표시 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x git sp](/ko/mod/git/sp.md) | 주로 중국에서 Bitbucket, Codeberg, GitHub, GitLab 접근을 최적화하기 위한 것으로, 단축명 설정과 프록시 구성을 포함합니다 |
| [x git b](/ko/mod/git/b.md) | 강화된 브랜치 관리자 |
| [x git cfg](/ko/mod/git/cfg.md) | git 설정 관리자 |
| [x git part](/ko/mod/git/part.md) | 부분 저장소 관리 |
| [x git si](/ko/mod/git/si.md) | 커밋 후 푸시 |
| [x git ci](/ko/mod/git/ci.md) | 저장소의 변경 사항을 기록하며 AI 생성 커밋 메시지를 선택적으로 사용할 수 있습니다 |
| [x git co](/ko/mod/git/co.md) | 브랜치를 전환하거나 워킹 트리 파일 복원 |
| [x git cl](/ko/mod/git/cl.md) | 경량 클론, LFS 대용량 파일을 건너뜀 (GIT_LFS_SKIP_SMUDGE=1) |
| [x git clone](/ko/mod/git/clone.md) | 모든 옵션을 지원하는 완전 클론. 클론 후 자동으로 gitconfig를 적용합니다 |
| [x git a](/ko/mod/git/a.md) | `git add`의 축약 별칭. 파일 내용을 인덱스에 추가 |
| [x git ac](/ko/mod/git/ac.md) | `git add . && git commit -m`의 축약 별칭 |
| [x git ss](/ko/mod/git/ss.md) | `git status -s`의 축약 별칭. 워킹 트리 상태를 짧은 형식으로 출력 |
| [x git s](/ko/mod/git/s.md) | 워킹 트리 상태 표시(기본 하위 명령) |
| [x git sm](/ko/mod/git/sm.md) | `git submodule`의 축약 별칭. 서브모듈 초기화, 업데이트 또는 검사 |
| [x git st](/ko/mod/git/st.md) | `git subtree`의 축약 별칭. 서브트리 참조 관리 |
| [x git pullr](/ko/mod/git/pullr.md) | 로컬 저장소를 업데이트하여 원격 저장소와 동기화 유지 |
| [x git pushr](/ko/mod/git/pushr.md) | 로컬 저장소의 변경 사항을 지정한 원격 저장소로 푸시 |
| [x git sy](/ko/mod/git/sy.md) | git 동기화 작업 |
| [x git last](/ko/mod/git/last.md) | 최신 로그 정보 출력 |
| [x git unadd](/ko/mod/git/unadd.md) | 현재 HEAD를 지정된 상태로 되돌립니다 |
| [x git is](/ko/mod/git/is.md) | git 상태 판정 |
| [x git meta](/ko/mod/git/meta.md) | git 메타 정보 조회기 |
| [x git rootout](/ko/mod/git/rootout.md) | 지정된 파일과 그 전체 git 기록을 삭제 |
| [x git track](/ko/mod/git/track.md) | 원격 브랜치를 추적하고 연결 |
| [x git update](/ko/mod/git/update.md) | 원격 저장소 가져오기 또는 클론 |
| [x git backup](/ko/mod/git/backup.md) | 현재 저장소를 다른 저장소로 백업 |
| [x git all](/ko/mod/git/all.md) | git 일괄 작업 |
| [x git pupu](/ko/mod/git/pupu.md) | git pull 및 git push |
| [x git push](/ko/mod/git/push.md) | 브랜치 푸시 |
| [x git pull](/ko/mod/git/pull.md) | 현재 브랜치 pull |
| [x git c](/ko/mod/git/c.md) | 현재 저장소 멤버 관리 |
| [x git i](/ko/mod/git/i.md) | 현재 저장소 issue 관리 |
| [x git pr](/ko/mod/git/pr.md) | 현재 저장소 PR 관리 |
| [x git info](/ko/mod/git/info.md) | 현재 저장소 정보 표시 |
| [x git lz](/ko/mod/git/lz.md) | lazygit GUI 로 커밋, 병합, 푸시하고 브랜치를 확인하거나 전환 |
