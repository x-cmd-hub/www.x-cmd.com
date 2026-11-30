---
url: /ko/mod/gitconfig.md
---
# x gitconfig

Git 설정 관리
## 소개



선언적 YAML 파일로 프로젝트의 Git 설정을 관리합니다. 프로젝트의 `.git/config` 파일을 관리하는 즉시 쓸 수 있는 방법을 제공합니다.



## 사용법


1. 프로젝트 루트 디렉터리에 `.x-cmd/git/config.yml`이라는 이름의 선언적 설정 파일을 만듭니다.
2. Git 설정을 적습니다. 설정 작성 방법을 두 가지 제공하는데, 코드 예시는 다음과 같습니다:
```yml
# 1. `.`로 계층 관계를 표현합니다.
core.editor: vim
# 2. 중첩된 객체를 사용합니다.
core:
  editor: vim
```
3. 변경 사항을 적용할 명령을 실행합니다: `x gitconfig apply`



## theme 모듈과 함께 써 변경 알림 받기



[theme](/ko/mod/theme.md) 모듈은 프로젝트 디렉터리의 설정 파일 수정 시간을 비교합니다. 명령 프롬프트에 변경 알림을 끼워 넣어, 필요할 때 사용자가 설정을 적용하도록 안내합니다.


```ansi
[90mGit configure modified. Run `x gitconfig apply`[0m
[35m~/project[0m [34m(main)[0m [32m$[0m
```



## 저장소를 clone한 뒤 설정하기



`x git clone`, `x gh cl`, `x gt cl` 같은 x-cmd git 계열 CLI 명령으로 프로젝트를 clone하면 설정을 적용하는 `apply`가 자동으로 실행됩니다.

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x gitconfig apply](/ko/mod/gitconfig/apply.md) | git 설정 yml 을 적용합니다 |
