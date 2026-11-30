---
url: /ko/mod/cwe/ls.md
---
# x cwe ls

캐시된 모든 CWE 행을 스트리밍합니다. TTY → fzf 선택기, 파이프 → TSV. 캐시가 오래된 경우(30일 초과) 자동으로 새로 고칩니다.

## 예시

자동: stdout 가 TTY 면 fzf 선택기, 파이프면 원본 TSV. 캐시가 30vz 이상 지났으면 자동 갱신

```sh
x cwe ls
```

원본 TSV 강제 출력 (awk/grep/fzf --filter 로 파이프하기 좋음)

```sh
x cwe ls --tsv
```

각 행을 사람이 읽기 좋은 블록으로 스트리밍

```sh
x cwe ls --yml
```

각 행을 JSON 으로 스트리밍 (한 줄에 한 레코드)

```sh
x cwe ls --json
```

각 행을 CSV 로 스트리밍

```sh
x cwe ls --csv
```

깔끔한 고정폭 테이블 (머리글 + 정렬된 열)

```sh
x cwe ls --table
```

대화형 fzf 선택기 강제 실행 (미리보기 패널 = 전체 레코드)

```sh
x cwe ls fz
```

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x cwe ls fz](#x-cwe-ls-fz) | 대화형 fzf 선택기 (미리보기 패널 = 전체 레코드) |


### x cwe ls fz

대화형 fzf 선택기 (미리보기 패널 = 전체 레코드)


- **사용법**:

```sh
x cwe ls fz|--fz
```