---
url: /ko/mod/repo/ls.md
---
# x repo ls

클론된 모든 코드 저장소 나열

## 사용법

```sh
x repo ls [FLAGS]
```

## 플래그

| 이름, 줄임 | 설명 |
| ------- | ------- |
| `--raw` | 원시 경로 출력 (provider/org/repo) |
| `--tsv` | TSV 테이블 형식으로 출력 (provider, owner, name, filepath) |
| `--csv` | CSV 테이블 형식으로 출력 |
| `--app` | 대화형 csv 앱 브라우저 |
| `--auto` | 자동 모드 (TTY→app, 파이프→tsv) |
