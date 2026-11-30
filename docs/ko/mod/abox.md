---
url: /ko/mod/abox.md
---
# x abox

abox는 AI 에이전트 Docker 컨테이너를 관리하는 명령줄 도구입니다.

컨테이너를 빠르게 시작, 중지, 재시작할 수 있으며,

tmux, ssh, exec 등을 통해 컨테이너와 상호작용할 수 있습니다.

AI 프로그래밍 에이전트(예: Claude Code, Codex, OpenCode)의 로컬 개발과 테스트에 적합합니다.


::: tip 빠른 시작:
1. 컨테이너 시작: `x abox start`
2. 컨테이너에 연결하고 claude 라는 이름의 tmux 세션 열기: `x abox tmux :claude`
3. 컨테이너 중지: `x abox stop`
:::


## 예시

기본 컨테이너 시작 (SSH 없음)

```sh
x abox start
```

SSH(무작위 비밀번호)로 컨테이너 시작

```sh
x abox start --pass - --port 2222
```

SSH 키로 이름 있는 컨테이너 시작

```sh
x abox start --key ~/.ssh/id_rsa.pub --port 2222 -n mybox
```

기본 컨테이너 제거

```sh
x abox rm
```

모든 abox 컨테이너 나열

```sh
x abox ls
```

tmux를 통해 기본 컨테이너에 연결

```sh
x abox t
```

컨테이너에서 'claude' 라는 이름의 tmux 세션 시작

```sh
x abox tmux :claude
```

기본 컨테이너 중지

```sh
x abox stop
```

기본 컨테이너 일시 중지

```sh
x abox pause
```

기본 컨테이너 재개

```sh
x abox resume
```

기본 컨테이너에서 대화형 bash 시작

```sh
x abox cmdi bash
```

모든 abox 컨테이너와 이미지 정리

```sh
x abox clearall
```

abox 이미지가 있는지 확인 (없으면 자동 재빌드)

```sh
x abox prepare
```

abox 이미지 강제 재빌드 (캐시 무시)

```sh
x abox rebuild
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x abox start](/ko/mod/abox/start.md) | 새 abox 컨테이너 시작 |
| [x abox stop](/ko/mod/abox/stop.md) | 지정된 abox 컨테이너 중지 |
| [x abox restart](/ko/mod/abox/restart.md) | 지정된 abox 컨테이너 재시작 |
| [x abox pause](/ko/mod/abox/pause.md) | 지정된 abox 컨테이너 일시 중지 |
| [x abox resume](/ko/mod/abox/resume.md) | 지정된 abox 컨테이너 재개 |
| [x abox rm](/ko/mod/abox/rm.md) | 지정된 abox 컨테이너 제거 |
| [x abox ls](/ko/mod/abox/ls.md) | 모든 abox 컨테이너 나열 |
| [x abox fz](/ko/mod/abox/fz.md) | FZF를 사용해 abox 컨테이너를 대화형으로 선택 |
| [x abox tmux](/ko/mod/abox/tmux.md) | tmux를 통해 컨테이너에 연결 |
| [x abox cmd](/ko/mod/abox/cmd.md) | 컨테이너에서 명령 실행 (비대화형) |
| [x abox cmdi](/ko/mod/abox/cmdi.md) | 컨테이너에서 명령 실행 (대화형) |
| [x abox login](/ko/mod/abox/login.md) | 컨테이너에 로그인 (bash 시작) |
| [x abox clearall](/ko/mod/abox/clearall.md) | 모든 abox 컨테이너와 이미지 중지 및 제거 |
| [x abox prepare](/ko/mod/abox/prepare.md) | abox 이미지가 있는지 확인하고 없으면 다시 빌드 |
| [x abox rebuild](/ko/mod/abox/rebuild.md) | 캐시를 건너뛰고 ubuntu 베이스에서 abox 이미지 다시 빌드 |
