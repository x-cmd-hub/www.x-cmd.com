---
url: /ko/mod/install/--printcmd.md
---
# x install --printcmd

소프트웨어의 설치 명령만 출력합니다(실행하지 않음)

## 예시

bun의 설치 명령 출력

```sh
x install --printcmd bun
```

bun의 설치 명령을 JSON 형식으로 출력

```sh
x install --printcmd --json bun
```

## 사용법

```sh
x install --printcmd|--dry-run [FLAGS] <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 조회할 소프트웨어 이름 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--json` | JSON 형식으로 출력(AI 에이전트용) |
| `--yml` | YAML 형식으로 출력 |
