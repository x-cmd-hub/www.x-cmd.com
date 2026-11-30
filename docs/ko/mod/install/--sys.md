---
url: /ko/mod/install/--sys.md
---
# x install --sys

시스템 패키지 관리자(brew, apt, dnf, apk 등)로 설치

## 예시

시스템 패키지 관리자로 bun 설치

```sh
x install --sys bun
```

시스템 패키지 관리자로 bun을 설치하는 명령 출력

```sh
x install --sys --printcmd bun
```

시스템 패키지 관리자를 직접 사용해 bun 설치(기록된 방법 건너뛰기)

```sh
x install --sys --direct bun
```

## 사용법

```sh
x install --sys [FLAGS] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 설치할 소프트웨어 이름 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--direct` | 기록된 설치 방법을 건너뛰고 시스템 패키지 관리자를 직접 사용해 설치 |
| `--printcmd`, `--dry-run` | 시스템 패키지 관리자의 설치 명령 출력(실행하지 않음) |
