---
url: /ko/mod/uninstall/rm.md
---
# x uninstall rm

지정된 패키지 관리자로 설치된 소프트웨어 제거

## 예시

brew로 설치한 bat 제거

```sh
x uninstall rm brew bat
```

## 사용법

```sh
x uninstall rm <#1> <#2>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 패키지 관리자<br>`brew` &#124; `apt` &#124; `dnf` &#124; `apk` &#124; `pacman` ... |
| `#2` | 소프트웨어 이름 |
