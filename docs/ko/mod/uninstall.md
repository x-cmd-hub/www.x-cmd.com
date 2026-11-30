---
url: /ko/mod/uninstall.md
---
# x uninstall

다양한 운영 체제에서 설치된 소프트웨어를 빠르게 조회하고 제거합니다.


::: tip
현재 지원되는 패키지 관리자는 다음뿐입니다: brew, scoop, apt, dnf, apk, pacman, pixi, xpkg.
:::


## 예시

대화형 앱을 사용해 설치된 소프트웨어를 나열하고 제거하기

```sh
x uninstall
```

brew로 설치한 bat 제거

```sh
x uninstall brew bat
```

x-cmd 제거

```sh
x uninstall self
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x uninstall ls](/ko/mod/uninstall/ls.md) | 시스템 및 서드파티 패키지 관리자로 설치된 소프트웨어 목록 보기 |
| [x uninstall rm](/ko/mod/uninstall/rm.md) | 지정된 패키지 관리자로 설치된 소프트웨어 제거 |
| [x uninstall self](/ko/mod/uninstall/self.md) | x-cmd 제거 |
