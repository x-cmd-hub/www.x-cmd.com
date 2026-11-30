---
url: /ko/mod/install/--withtool.md
---
# x install --withtool

지정한 패키지 관리자로 설치


::: tip 기본적으로 기록된 설치 방법을 검색합니다. --direct를 쓰면 검색을 건너뛰고 패키지 관리자를 직접 호출합니다:
x install --withtool brew bun — brew로 bun을 설치하는 기록된 방법 검색

x install --withtool brew --direct bun — brew로 bun을 직접 설치
:::


## 예시

brew로 vim과 bun 설치

```sh
x install --withtool brew vim bun
```

brew로 vim과 bun을 설치하는 명령 출력(실행하지 않음)

```sh
x install --withtool brew --printcmd vim bun
```

brew로 bun을 직접 설치(기록된 방법 건너뛰기)

```sh
x install --withtool brew --direct bun
```

## 사용법

```sh
x install --withtool [FLAGS] <#1> <#2>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 패키지 관리자 이름(brew, apt, npm, pip, go, cargo, pixi, pkgx 등) |
| `#2` | 설치할 소프트웨어 이름 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--direct` | 기록된 설치 방법을 건너뛰고 패키지 관리자를 직접 사용해 설치 |
| `--printcmd` | 지정된 도구의 설치 명령 출력(실행하지 않음) |
