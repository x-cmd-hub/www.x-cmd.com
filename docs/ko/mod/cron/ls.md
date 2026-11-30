---
url: /ko/mod/cron/ls.md
---
# x cron ls

현재 네임스페이스의 모든 작업 나열 (TSV: name pattern desc once last_start last_end last_status last_exit_code cmd)


::: tip
TSV 출력이라 파이프 처리에 적합하며, x cron ls &#124; grep 와 결합해 작업을 필터링할 수 있습니다
:::


## 사용법

```sh
x cron ls|list [OPTIONS] [FLAGS]
```

## 옵션

| 이름, 줄임 | 기본값 | 설명 |
| ------- | ------- | ------- |
| `--ns` |  | 네임스페이스 지정 (기본값 DEFAULT) |


## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--tsv` | TSV 형식으로 출력 |
| `--auto` | 출력 형식 자동 감지 |
