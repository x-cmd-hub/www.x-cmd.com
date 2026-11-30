---
url: /ko/mod/install/--printinfo.md
---
# x install --printinfo

소프트웨어의 상세 정보와 모든 설치 방법을 출력합니다(실행하지 않음)

## 예시

bun의 상세 정보와 모든 설치 방법 출력

```sh
x install --printinfo bun
```

bun의 상세 정보와 모든 방법을 JSON 형식으로 출력

```sh
x install --printinfo --json bun
```

## 사용법

```sh
x install --printinfo|--cat [FLAGS] <#1>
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
