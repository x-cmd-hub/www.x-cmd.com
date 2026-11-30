---
url: /ko/mod/githook.md
---
# x githook

Git 훅 관리
## 소개



YAML 선언적 설정 파일로 프로젝트의 Git Hooks를 관리합니다.



Git Hooks: Git 작업 중에 실행되도록 정의할 수 있는 사용자 정의 스크립트입니다. 예를 들어 커밋 전에 코드 스타일 확인, 데이터 lint 같은 것을 수행합니다.



[gitconfig](/ko/mod/gitconfig.md) 모듈을 개발하면서 Git Hooks를 관리하는 방식이 언어 생태계마다 다르다는 점을 알게 됐습니다. 예를 들어 Node.js에는 Husky, Python에는 pre-commit이 있고, 이런 도구들은 대체로 언어 런타임에 의존하며 설정과 사용 방법도 서로 다릅니다.



이런 이유로 gitconfig 모듈에서 Git Hooks 관리 부분을 분리해 githook 모듈을 만들었습니다. 이 모듈은 Git Hooks를 관리하는 더 범용적이고 편리한 방법을 제공하는 것을 목표로 하며, 추가 패키지를 따로 설치하지 않고도 바로 쓸 수 있는 Git Hooks 관리 도구를 제공합니다.



## 사용법


1. 프로젝트 루트 디렉터리에 `.x-cmd/git/hook.yml`이라는 이름의 선언적 설정 파일을 만듭니다.
2. 설정 파일에 Git Hooks 명령을 적습니다. 예를 들어:
```yml
pre-commit: echo "pre-commit"
post-commit: |
  echo "post-commit-1"
  echo "post-commit-2"
```
3. 변경 사항을 적용할 명령을 실행합니다: `x githook apply`



## 자동 설정 `apply`



프로젝트에서 `x githook apply` 또는 `x gitconfig apply` 명령을 처음 실행한 뒤 hook 설정을 변경하면, hook이 실행되기 전에 파일 수정 시간을 기준으로 hook 설정이 자동으로 갱신됩니다.



:::info

효율적인 이유로 hook 실행 환경에는 x-cmd를 로드하지 않습니다.



hook 환경에서 `x`를 쓰려면 다음 방법으로 로드할 수 있습니다:
```yml
pre-commit: |
  . "$HOME/.x-cmd.root/X"
  x cowsay "pre-commit"
```

:::



## 저장소를 clone한 뒤 설정하기



`x git clone`, `x gh cl`, `x gt cl` 같은 x-cmd git 계열 CLI 명령으로 프로젝트를 clone하면 설정을 적용하는 `apply`가 자동으로 실행됩니다.

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x githook apply](/ko/mod/githook/apply.md) | yml 구성 파일 적용 |
| [x githook clear](/ko/mod/githook/clear.md) | 후크 파일을 삭제하고 설정을 해제 |
