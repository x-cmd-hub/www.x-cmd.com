---
url: /ko/mod/pacman.md
---
# x pacman

pacman 명령줄 경험을 대화형 UI, 미러 관리, 프록시 설정으로 강화합니다

## 예시

대화형 앱으로 소프트웨어 도구를 검색하고 설치.

```sh
x pacman
```

fzf 설치

```sh
x pacman install fzf
```

로컬 데이터 업데이트 및 시스템 업그레이드

```sh
x pacman -Syu
```

네이티브 pacman 명령의 도움말 문서 보기

```sh
x pacman -- -h
```

## 사용법

```sh
x pacman [FLAGS] [SUB_COMMAND] <#n>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#n` | `pacman` 하위 명령이나 옵션을 확장 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--runmain`, `--` | pacman 명령을 직접 실행 |


## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x pacman install](/ko/mod/pacman/install.md) | 소프트웨어 도구 설치 (대화형 환경에서는 대화형 APP이 기본으로 사용됩니다). |
| [x pacman browse](/ko/mod/pacman/browse.md) | 브라우저에서 pacman 위키 열기 |
| [x pacman ls](/ko/mod/pacman/ls.md) | 설치된 소프트웨어 목록 표시 |
| [x pacman la](/ko/mod/pacman/la.md) | 설치 가능한 소프트웨어 목록 표시 |
| [x pacman proxy](/ko/mod/pacman/proxy.md) | pacman이 현재 사용하는 프록시를 표시하거나 변경 |
| [x pacman mirror](/ko/mod/pacman/mirror.md) | pacman이 현재 사용하는 미러를 표시하거나 변경 |
