---
url: /ko/mod/worker/ls.md
---
# x worker ls

모든 워커 나열


::: tip 기본값은 TSV입니다. 열은 다음과 같습니다: name(워커 이름), pid(프로세스 ID), fingerprint(프로세스 핑거프린트), stime(시작 epoch), state(ongoing / done).
구조화된 출력은 --json 또는 --yml을 사용하세요.
:::


## 사용법

```sh
x worker ls [OPTIONS] [FLAGS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--ns` |  | 네임스페이스 지정 |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--tsv` | TSV 형식으로 출력 |
| `--json` | JSON 형식으로 출력 |
| `--yml` | YAML 형식으로 출력 |
