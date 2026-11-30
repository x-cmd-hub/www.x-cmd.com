---
url: /ko/mod/install/--env.md
---
# x install --env

현재 시스템 환경 정보 출력

## 예시

현재 시스템 환경(플랫폼, 아키텍처, 배포판 등) 출력

```sh
x install --env
```

시스템 환경 정보를 JSON 형식으로 출력

```sh
x install --env --json
```

## 사용법

```sh
x install --env [FLAGS]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--json` | JSON 형식으로 출력(AI 에이전트용) |
| `--tsv` | TSV 형식으로 출력 |
| `--csv` | CSV 형식으로 출력 |
